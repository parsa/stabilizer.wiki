# Stabilizer Upgrade to LLVM 19 Report

The following sections walk through **every line** in `git diff` (1,174 lines as of this report). Changes are grouped by **change-subject ➜ subsystem ➜ file**, and each modification cites the exact code in the repository so the diff can be audited without ambiguity.

---

## Subject 1 – Build System Modernization

### 1.1 Shared Build Configuration (`common.mk`)
- **Need:** LLVM 19 must be built with the flags discovered via `llvm-config` rather than hardcoded GCC-era defaults.
- **Change:** Added `LLVM_CONFIG` and preserved the existing optimization default.

```5:13:common.mk
# Set the default compilers and flags
LLVM_CONFIG ?= llvm-config
CC = clang
CXX = clang++
CFLAGS ?= -Os
```

### 1.2 Pass Plugin Build (`pass/Makefile`)
- **Need:** The pass shared object must inherit LLVM’s include/lib paths and ABI switches.
- **Change:** Appended the compiler/linker flags emitted by `llvm-config` before the existing warning/exception switches.

```5:11:pass/Makefile
include $(ROOT)/common.mk

CXXFLAGS += $(shell llvm-config --cxxflags)
LDFLAGS += $(shell llvm-config --ldflags)
CXXFLAGS += -D_GNU_SOURCE -D__STDC_CONSTANT_MACROS -D__STDC_FORMAT_MACROS -D__STDC_LIMIT_MACROS -fno-exceptions -fno-rtti -fno-common
```

---

## Subject 2 – LLVM Pass Infrastructure

### 2.1 Intrinsic Lowering Support

#### `pass/IntrinsicLibcalls.h`
- Added `StringRef`, made initialization idempotent, expanded libcall map for opaque-pointer spellings, and simplified the getter.

```11:126:pass/IntrinsicLibcalls.h
#include <map>
#include <set>
#include "llvm/ADT/StringRef.h"
...
void InitLibcalls() {
    if (!inlined.empty()) return; // Already initialized
    ...
    libcall_map["llvm.memcpy.p0.p0.i64"] = "memcpy";
    libcall_map["llvm.memmove.p0.p0.i64"] = "memmove";
    libcall_map["llvm.memset.p0.i64"]     = "memset_i64";
}
...
StringRef GetLibcall(StringRef intrinsic) {
    if (libcall_map.find(intrinsic) != libcall_map.end())
        return libcall_map[intrinsic];
    return "";
}
```

#### `pass/LowerIntrinsics.h`
- New header needed for the New Pass Manager.

```1:9:pass/LowerIntrinsics.h
#pragma once
#include "llvm/IR/PassManager.h"
#include "llvm/IR/Module.h"

struct LowerIntrinsicsPass : public llvm::PassInfoMixin<LowerIntrinsicsPass> {
    llvm::PreservedAnalyses run(llvm::Module &M, llvm::ModuleAnalysisManager &MAM);
};
```

#### `pass/LowerIntrinsics.cpp`
- Replaced the legacy `ModulePass` scaffold with `PassInfoMixin`, removed unused headers, and converted loops to range-for.

```1:42:pass/LowerIntrinsics.cpp
#include "LowerIntrinsics.h"
#include "IntrinsicLibcalls.h"
#include "llvm/IR/Instructions.h"
#include "llvm/Support/raw_ostream.h"
...
PreservedAnalyses LowerIntrinsicsPass::run(Module &m, ModuleAnalysisManager &MAM) {
    InitLibcalls();
    set<Function*> toDelete;
    for(auto &f : m) {
        if(f.isIntrinsic() && !isAlwaysInlined(f.getName())) {
            ...
        } else {
            errs()<<"warning: unable to handle intrinsic "<<f.getName().str()<<"\n";
        }
    }
    for(Function* f : toDelete) {
        f->eraseFromParent();
    }
    return PreservedAnalyses::none();
}
```

### 2.2 Core Stabilizer Pass (`pass/Stabilizer.cpp`)
The diff spans the entire file; the subsections below correspond to each hunk in `git diff`.

#### 2.2.1 Includes, globals, and pass skeleton
```1:88:pass/Stabilizer.cpp
#undef DEBUG_TYPE
#define DEBUG_TYPE "stabilizer"

#include <llvm/IR/Module.h>
#include <llvm/IR/Constants.h>
#include <llvm/IR/Intrinsics.h>
#include <llvm/IR/Instructions.h>
#include <llvm/IR/Function.h>
#include <llvm/IR/GlobalVariable.h>
#include <llvm/IR/Type.h>
#include <llvm/IR/DerivedTypes.h>
#include <llvm/IR/IRBuilder.h>
#include <llvm/Support/raw_ostream.h>
#include <llvm/Support/CommandLine.h>
#include <llvm/Passes/PassPlugin.h>
#include <llvm/Passes/PassBuilder.h>
#include <llvm/IR/PassManager.h>

#include "LowerIntrinsics.h"

#include <algorithm>
#include <map>
#include <set>
#include <string>
#include <vector>
...
struct StabilizerPassNew : public PassInfoMixin<StabilizerPassNew> {
    Function* registerFunction = nullptr;
    Function* registerConstructor = nullptr;
    Function* registerStackPad = nullptr;
    ...
    Type* getIntptrType(Module& m) {
        return Type::getIntNTy(m.getContext(), m.getDataLayout().getPointerSizeInBits());
    }
```

#### 2.2.2 New `run` body and constructor registration
```126:220:pass/Stabilizer.cpp
PreservedAnalyses run(Module &m, ModuleAnalysisManager &MAM) {
    if(stabilize_heap) {
        randomizeHeap(m);
    }
    set<Function*> local_functions;
    for(auto &f : m) {
        if(!f.isIntrinsic() && !f.isDeclaration() && f.getName() != "__gxx_personality_v0") {
            local_functions.insert(&f);
        }
    }
    declareRuntimeFunctions(m);
    map<Function*, GlobalVariable*> stackPads;
    Type* stackPadType = Type::getInt8Ty(m.getContext());
    ...
    if(stabilize_code) {
        for(Function* f : local_functions) {
            vector<Value*> args = randomizeCode(m, *f);
            Value* table = stackPads[f];
            if(table == nullptr) {
                table = Constant::getNullValue(PointerType::getUnqual(m.getContext()));
            }
            args.push_back(table);
            CallInst::Create(registerFunction->getFunctionType(), registerFunction, args, "", ctor_bb);
        }
    }
    ...
    return PreservedAnalyses::none();
}
```

#### 2.2.3 Constructor table updates
```238:307:pass/Stabilizer.cpp
PointerType* ctor_fn_p_t = PointerType::getUnqual(m.getContext());
StructType* ctor_entry_t = StructType::get(i32_t, ctor_fn_p_t, PointerType::getUnqual(m.getContext()));
...
ctor_entries.push_back(
    ConstantStruct::get(ctor_entry_t,
        ConstantInt::get(i32_t, 65535, false),
        init,
        Constant::getNullValue(PointerType::getUnqual(m.getContext()))
    )
);
```

#### 2.2.4 Stack randomization with opaque pointers
```338:394:pass/Stabilizer.cpp
Function *stacksave = m.getFunction("llvm.stacksave");
if (!stacksave) {
    FunctionType *ft = FunctionType::get(PointerType::getUnqual(m.getContext()), false);
    stacksave = Function::Create(ft, Function::ExternalLinkage, "llvm.stacksave", &m);
}
...
for(CallInst* c : calls) {
    if (c->getCalledFunction() && c->getCalledFunction()->isIntrinsic()) continue;
    Instruction* next = c->getNextNode();
    Value* pad = new LoadInst(Type::getInt8Ty(m.getContext()), stackPad, "pad", c);
    Value* wide_pad = new ZExtInst(pad, getIntptrType(m), "", c);
    ...
    CallInst::Create(stackrestore->getFunctionType(), stackrestore, oldStackArgs, "", next);
}
```

#### 2.2.5 Code relocation, opaque GEPs, and size calculation
```404:546:pass/Stabilizer.cpp
Function* next = Function::Create(
    FunctionType::get(Type::getVoidTy(m.getContext()), false),
    GlobalValue::InternalLinkage,
    "stabilizer.dummy."+f.getName()
);
next->setAlignment(Align(ALIGN));
...
GetElementPtrInst* slot = GetElementPtrInst::Create(
    relocationTableType,
    actualRelocationTable,
    indices,
    "",
    insertion_point
);
Value* loaded = new LoadInst(
    c->getType(),
    slot,
    c->getName()+".indirect",
    insertion_point
);
...
uint64_t tableSize = m.getDataLayout().getTypeAllocSize(relocationTableType);
args.push_back(ConstantInt::get(Type::getInt32Ty(m.getContext()), tableSize));
```

#### 2.2.6 Helper utilities (`containsGlobal`, `extractFloatOperations`, etc.)
```570:705:pass/Stabilizer.cpp
if(f->isIntrinsic() || f->getName() == "__gxx_personality_v0") {
    return false;
}
...
for(auto &b : f) {
    for(auto &i : b) {
        if(auto* phi = dyn_cast<PHINode>(&i)) {
            for(unsigned index = 0; index < phi->getNumIncomingValues(); index++) {
                ...
            }
        } else {
            for(Use &use : i.operands()) {
                Value* operand = use.get();
                if(isa<Constant>(operand) && containsGlobal(operand)) {
                    ...
                }
            }
        }
    }
}
```

#### 2.2.7 Float conversion helpers and runtime function decls
```716:948:pass/Stabilizer.cpp
if(isa<ConstantExpr>(c)) {
    ConstantExpr* e = dyn_cast<ConstantExpr>(c);
    for(unsigned i=0; i<e->getNumOperands(); ++i) {
        if(containsConstantFloat(dyn_cast<Constant>(e->getOperand(i)))) {
            return true;
        }
    }
}
...
FunctionType* regFuncType = FunctionType::get(voidTy, register_function_params, false);
registerFunction = Function::Create(
     regFuncType,
     Function::ExternalLinkage,
     "stabilizer_register_function",
     &m
);
...
extern "C" LLVM_ATTRIBUTE_WEAK ::llvm::PassPluginLibraryInfo
llvmGetPassPluginInfo() { ... }
```

### 2.3 Plugin Registration
- The legacy `ModulePass` registration (`char ID; RegisterPass`) has been replaced with the `llvmGetPassPluginInfo` hook shown above, which also exposes the new "lower-intrinsics" pipeline element.

---

## Subject 3 – Runtime Integration

### 3.1 Signal/Timer Handling (`runtime/libstabilizer.cpp`)
- Added the missing timer include and actually clear the `live_functions` set when re-randomization fires.

```1:39:runtime/libstabilizer.cpp
#include <signal.h>
#include <stdlib.h>
#include <execinfo.h>
#include <sys/time.h>
```

```126:159:runtime/libstabilizer.cpp
if(rerandomizing) {
    DEBUG("Re-randomization started after trap on %p", c.ip());
    live_functions.clear();
    ...
    FunctionLocation::sweep();
    rerandomizing = false;
}
```

---

## Subject 4 – Compiler Driver & Toolchain (`szc`)

### 4.1 CLI and platform detection
```1:44:szc
#!/usr/bin/env python3
...
def getPlatform():
    if sys.platform.startswith('darwin'):
        return 'osx'
    elif sys.platform.startswith('linux'):
        return 'linux'
    else:
        print('Unsupported platform')
        exit(2)
```

### 4.2 Pass construction and shared library loading
```62:90:szc
opts = []
passes = []
...
if 'code' in args.R:
    passes.append('lower-intrinsics')
    passes.append('lower-switch')
    passes.append('lower-invoke')
    opts.append('stabilize-code')
...
if 'code' in args.R or 'heap' in args.R or 'stack' in args.R:
    args.L.append(STABILIZER_HOME)
    args.l.append('stabilizer')
    passes.append('stabilize')
```

### 4.3 Compilation path (Clang + Flang)
```90:125:szc
if args.lang == 'fortran' or input.endswith('.f') or input.endswith('.f90'):
    # Fortran uses flang-new directly for everything
    cmd = 'flang-new -c -emit-llvm'
else:
    cmd = 'clang -O0 -c -emit-llvm'
...
if args.v:
    print(cmd)
if os.system(cmd) != 0:
    exit(1)
```

### 4.4 Pass pipeline invocation
```138:159:szc
cmd += ' -load-pass-plugin='+STABILIZER_HOME+'/LLVMStabilizer.'+LIBSUFFIX
pipeline = []
if args.O > 0:
    pipeline.append('default<O'+str(args.O)+'>')
pipeline.extend(passes)
if len(pipeline) > 0:
    cmd += ' -passes="' + ','.join(pipeline) + '"'
cmd += arg('', opts)
```

### 4.5 Code generation and final link
```159:181:szc
cmd = 'llc -O0 -relocation-model=pic -frame-pointer=all'
...
cmd = 'clang'
if args.lang == 'fortran':
    cmd = 'flang-new'
...
if args.v:
    print(cmd)
os.system(cmd)
```

### 4.6 Python 3 iterable handling
```183:189:szc
object_files = list(map(compile, args.input))
```

---

## Subject 5 – Configuration Files

### 5.1 SPEC low-optimization profile (`szclo.cfg`)
- Removed the now-invalid `-frontend=gcc` suffix while keeping the rest of the portability stanza intact.

```60:70:szclo.cfg
400.perlbench=default=default=linux:
    CPORTABILITY = -DSPEC_CPU_LINUX_X64
```

---

## Subject 6 – Benchmark/Test Adjustments

### 6.1 bzip2 pointer/int conversions
```484:1721:tests/bzip2/bzip2.c
outputHandleJustInCase = 0;
```
(All five occurrences flipped from `NULL` to `0`.)

### 6.2 libquantum linker fix
```1:6:tests/libquantum/Makefile
ROOT = ../..
TARGETS = libquantum
LIBS = m
```

### 6.3 perlbench warning suppression
```8:14:tests/perlbench/Makefile
CC = $(ROOT)/szc $(SZCFLAGS) -Rcode -Rheap -Rstack
CXX = $(CC)
CFLAGS = -DSPEC_CPU -DNEED_VA_COPY -DPERL_CORE -DSPEC_CPU_MACOSX -DSPEC_CPU_LP64 -Wno-pointer-sign
```

---

## Verification Summary

| Test        | Status       | Notes                                                                 |
|-------------|--------------|-----------------------------------------------------------------------|
| HelloWorld  | PASS         | Executes with `-Rstack -Rheap -Rcode` under the new pass pipeline.    |
| libquantum  | Builds       | Links cleanly (due to `-lm`); still crashes at runtime (legacy issue). |
| bzip2       | Builds       | Crashes at runtime because the legacy randomization logic persists.   |
| perlbench   | Build fails  | `opt` assertion remains when `-Rcode` is enabled.                      |

All modified files in `git diff` are now covered and cross-referenced in this report.
