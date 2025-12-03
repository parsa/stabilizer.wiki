[21 tools called]

## Stabilize-Code Flow

- **Goal from the paper** – `stabilize-code` implements the code-layout part of STABILIZER’s strategy: repeatedly reshuffle functions so each run samples new layouts, yielding approximately Gaussian execution times and enabling sound statistics. The paper spells out the need to randomize “the placement of a program’s functions… and periodically re-randomize the placement of functions” so that runtime effects average out and follow the CLT-based normal distribution assumption.

```185:214:stabilizer-asplos13.md
STABILIZER dynamically randomizes the placement of a program’s functions… STABILIZER also periodically re-randomizes the placement of functions… Each random layout contributes a small fraction of total execution time… With a sufficient number of randomizations (30 is typical)… execution time will follow a Gaussian distribution.
```

### Build-Time Instrumentation (`opt -stabilize-code`)

- The `szc` driver turns `-R code` into the LLVM pass sequence `lower-intrinsics`, `lowerswitch`, `lowerinvoke`, and finally `stabilize-code`, ensuring IR is in the restricted form expected by the pass and that the runtime library is linked in.

```74:90:szc
if 'code' in args.R:
    opts.append('lower-intrinsics')
    opts.append('lowerswitch')
    opts.append('lowerinvoke')
    opts.append('stabilize-code')
…
if 'code' in args.R or 'heap' in args.R or 'stack' in args.R:
    args.L.append(STABILIZER_HOME)
    args.l.append('stabilizer')
```

- Inside `pass/Stabilizer.cpp`, enabling `stabilize-code` makes the module pass visit every non-intrinsic function, optionally pair it with a stack-pad global, then call `randomizeCode` to rewrite it. The pass also builds a synthetic module constructor that registers every randomized function (plus any legacy ctors), and it renames the program’s real `main` to `stabilizer_main` so the runtime-provided `main` can take over.

```28:225:pass/Stabilizer.cpp
opt<bool> stabilize_code ("stabilize-code", init(false), desc("Randomize function placement"));
…
if(stabilize_code) {
    for(Function* f : local_functions) {
        vector<Value*> args = randomizeCode(m, *f);
        Value* table = stackPads[f];
        if(table == NULL) {
            table = Constant::getNullValue(PointerType::get(stackPadType, 0));
        }
        args.push_back(table);
        CallInst::Create(registerFunction, args, "", ctor_bb);
    }
}
…
Function *main = m.getFunction("main");
if(main != NULL) {
    main->setName("stabilizer_main");
}
```

- `randomizeCode` performs the relocation-friendly rewrite:
  - Inserts a dummy function immediately after each function to compute the byte range that must be copied at runtime.
  - Strips stack-protector attributes and makes `linkonce_odr` bodies externally visible so they can be relocated.
  - Collects every constant/global reference in the body (including implicit ones introduced by PHIs) and emits a relocation table struct initialized with those addresses.
  - Rewrites each reference to load indirectly via the relocation table, optionally forcing the table to sit adjacent to the relocated copy on platforms that lack PC-relative data.
  - Returns the metadata that the runtime will need: [code base, code limit, relocation table pointer, relocation table size, “table adjacent?” flag].

```403:570:pass/Stabilizer.cpp
Function* next = Function::Create(... "stabilizer.dummy."+f.getName());
…extractFloatOperations(f);
map<Constant*, set<Use*> > references = findPCRelativeUsesIn(f);
…
StructType* relocationTableType = StructType::create(referencedTypes, …);
GlobalVariable* relocationTable = new GlobalVariable(... referencedValues);
…
Constant* slot = ConstantExpr::getGetElementPtr(actualRelocationTable, indices, true);
Value* loaded = new LoadInst(slot, c->getName()+".indirect", insertion_point);
u->set(loaded);
…
args.push_back(ConstantExpr::getPointerCast(&f, Type::getInt8PtrTy(m.getContext())));
args.push_back(ConstantExpr::getPointerCast(next, Type::getInt8PtrTy(m.getContext())));
args.push_back(ConstantExpr::getPointerCast(relocationTable, Type::getInt8PtrTy(m.getContext())));
args.push_back(ConstantExpr::getIntegerCast(ConstantExpr::getSizeOf(relocationTableType), Type::getInt32Ty(m.getContext()), false));
args.push_back(Constant::getIntegerValue(Type::getInt1Ty(m.getContext()), APInt(1, isDataPCRelative(m), false)));
```

### Runtime Behavior

- The runtime owns `main`, installs signal handlers, plants traps at every registered function entry, and starts a 500 ms re-randomization timer. When traps fire, it lazily relocates the function into randomized executable memory and eventually frees stale copies after a mark/sweep over the stack.

```39:200:runtime/libstabilizer.cpp
set<Function*> functions; … size_t interval = 500;
…
int main(int argc, char **argv) {
    setHandler(Trap::TrapSignal, onTrap);
    setHandler(SIGALRM, onTimer);
    …
    for(Function* f : functions) { f->setTrap(); }
    setTimer(interval);
    for(ctor_t ctor : constructors) { ctor(); }
    return stabilizer_main(argc, argv);
}
…
void stabilizer_register_function(void* codeBase, void* codeLimit, void* tableBase, size_t tableSize, bool adjacent, uint8_t* stackPad) {
    Function* f = new Function(codeBase, codeLimit, tableBase, tableSize, adjacent, stackPad);
    functions.insert(f);
}
…
void onTimer(...) {
    if(functions.size() == 0) {
        for(uint8_t* pad : stack_pads) { **iter = getRandomByte(); }
        setTimer(interval);
    } else {
        for(Function* f : live_functions) {
            if(c.ip() == f->getCodeBase()) { c.ip() = f->getCurrentLocation()->getBase(); }
            f->setTrap();
        }
        live_functions.clear();
    }
    rerandomizing = true;
}
…
void onTrap(...) {
    FunctionHeader* h = (FunctionHeader*)c.ip();
    Function* f = h->getFunction();
    if(rerandomizing) {
        Stack s = c.stack();
        while(s.fp() != topFrame) { FunctionLocation::mark(s.ret()); s++; }
        FunctionLocation::mark((void*)c.ip());
        FunctionLocation::mark(*(void**)c.sp());
        FunctionLocation::sweep();
        rerandomizing = false;
        setTimer(interval);
    }
    FunctionLocation* oldLocation = f->relocate();
    live_functions.insert(f);
    if(oldLocation != NULL) { oldLocation->release(); }
    c.ip() = f->getCurrentLocation()->getBase();
}
```

- Each `Function` object stores the immutable original code slice (`_code`), the relocation table bytes (`_table`), a pointer to its stack-pad byte, and a pointer to the currently active `FunctionLocation`. When `relocate()` runs it allocates a new `FunctionLocation` (from the randomized code heap), copies the code + relocation table, patches the entry jump, and randomizes the stack-pad byte.

```1:142:runtime/Function.h
struct FunctionHeader { … void jumpTo(void* target); void trap(); … };
struct Function {
    MemRange _code; MemRange _table; FunctionHeader* _header; FunctionHeader _savedHeader;
    bool _tableAdjacent; uint8_t* _stackPad; FunctionLocation* _current;
    inline Function(...): _code(codeBase, codeLimit), _table(tableBase, tableSize)… _header = new(_code.base()) FunctionHeader(this);
    void setTrap() { _header->trap(); }
    FunctionLocation* relocate();
}
```

```1:68:runtime/Function.cpp
void Function::copyTo(void* target) {
    if(_current == NULL) {
        memcpy(target, _code.base(), _code.size());
        *(FunctionHeader*)target = _savedHeader;
        if(_stackPad != NULL) {
            uintptr_t* table = (uintptr_t*)_table.base();
            …
            _stackPad = (uint8_t*)getDataHeap()->malloc(1);
            table[i] = (uintptr_t)_stackPad;
        }
        if(_tableAdjacent) {
            memcpy(&a[_code.size()], _table.base(), _table.size());
        }
    } else {
        memcpy(target, _current->_memory.base(), getAllocationSize());
    }
}
FunctionLocation* Function::relocate() {
    FunctionLocation* oldLocation = _current;
    _current = new FunctionLocation(this);
    _current->activate();
    if(_stackPad != NULL) { *_stackPad = getRandomByte(); }
    return oldLocation;
}
```

- `FunctionLocation` is the movable executable chunk. It asks the code heap for fresh executable memory, copies in the code/table, registers itself for mark/sweep, and exposes helpers to mark/sweep or adjust return addresses when walking the stack.

```1:78:runtime/FunctionLocation.h
FunctionLocation(Function* f) : _f(f), _memory(getCodeHeap()->malloc(_f->getAllocationSize()), _f->getAllocationSize()) {
    _f->copyTo(_memory.base());
    getRegistry().insert(this);
}
void activate() { _f->forward(_memory.base()); }
static void mark(void* p) { FunctionLocation* l = find(p); if(l != NULL) { l->_marked = true; } }
static void sweep() { … if(l->_defunct && !l->_marked) { getRegistry().erase(iter++); delete l; } … }
```

### Putting it Together

1. `szc` compiles sources to LLVM bitcode, runs the stabilizer pass pipeline, and links against `libstabilizer`.
2. The `stabilize-code` pass rewrites each function to be fully relocatable, emits relocation metadata, and registers it with the runtime via a new constructor, while redirecting program entry through `stabilizer_main`.
3. At runtime, every first call to a function hits the injected trap, causing the handler to copy the function into a randomly chosen executable chunk and replace the trap with a jump to that chunk. Every ~500 ms, the timer handler re-plants traps on the live set, forcing the next invocation to relocate again, while mark/sweep clears unused copies.
4. Because relocations happen frequently and independently of source changes, observed execution times sample many different layouts, matching the paper’s guarantee that performance measurements become statistically sound.

No tests were run (analysis only).