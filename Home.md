Welcome to the cstar wiki!

Currently an informal, unstructured, and incomplete set of notes on the internal operation of the Cstar compiler/interpreter
<pre>
Block Table cs_compile.h
    struct BTABREC
    {
        int LAST, LASTPAR, PSIZE, VSIZE, PARCNT;
    };
    one entry for each code block in the program - size BMAX + 1 (BMAX defined 150)
        and for each function prototype including parameter names
    BTAB[0] unused
    BTAB[1] pseudo-block for built-in names
    BTAB[2] is always the main program block
    LAST is the TAB subscript of the last declaration in this block; all declarations in this
    blook can be found by starting at TAB[LAST] and following TAB.LINK to get further TAB
    subscripts until LINK is 0
    LASTPAR is the TAB index of the last parameter declaration in the block
    PSIZE maybe the STACK prefix for this block (mostly 8)
    VSIZE is the STACK requirement for this block
    PARCNT the number of parameters to this block, parameters are the first declarations encountered
    in a block, so they are the last PARCNT declarations in the TAB.LINK chain

BLOCKR cs_interpret.h
   typedef struct BLOCKR {
        int START;  // range 0..STMAX
        int SIZE;   // range 0..STMAX
        BLKPNT NEXT;
    } BLOCKR;
    tracks free chunks of stack (S), real stack (RS), STARTMEM, SLOCATION
    first il->STKMAIN = BTAB[2].VSIZE + WORKSIZE (defined 30) are reserved
    il->STHEAD allcated as first BLOCKR
    STHEAD->START = il->STACKMAIN
          ->SIZE = STMAX (define 4000000) - STACKMAIN (rest of stack, and parallels)
          ->NEXT = null
typedef struct PROCESSDESCRIPTOR
    {  // from interpret
        int T;  // process's stack top index within stack frame
        int B;  // stack frame bottom
        int PC;  // process's program counter (index into ORDER type CODE array)
        int STACKSIZE;  // process's stack size (stack frame top)
        int DISPLAY[LMAX + 1];
        PROCPNT PARENT;
        int NUMCHILDREN;
        int BASE;
        double MAXCHILDTIME;
        double TIME;
        int FORLEVEL;
        int FORINDEX;
        int PROCESSOR;
        int ALTPROC;
        double WAKETIME;
        enum STATE
        {
            READY, RUNNING, BLOCKED, DELAYED, TERMINATED, SPINNING
        } STATE;
        int PID;
        double VIRTUALTIME;
        enum READSTATUS
        {
            NONE, ATCHANNEL, HASTICKET
        } READSTATUS;
        int FORKCOUNT;
        int JOINSEM;
        double MAXFORKTIME;
        enum PRIORITY
        {
            LOW, HIGH
        } PRIORITY;
        bool SEQON;
        bool GROUPREP;
    } PROCESSDESCRIPTOR;
typedef struct PROCESSDESCRIPTOR *PROCPNT;
    struct PROCESSDESCRIPTOR cs_interpret
    il->MAINPROC (PROCPNT) allocated as first PROCESSDESCRIPRTOR
    MAINPROC.PID = 0 (also index of PROCTAB entry ?)

PROCTAB cs_interpreter process table array of PMAX (defined 1024) + 1)
    struct PROCTAB {
        enum STATUS {NEVERUSED, EMPTY, RESERVED, FULL} STATUS;
        float VIRTIME;
        float BRKTIME;
        float PROTIME;
        PROCPNT RUNPROC;
        int NUMPROC;
        float STARTTIME;
        BUSYPNT BUSYLIST;
        float SPEED;
    } PROCTAB[PMAX+1];
    all array items initialized in INITIALIZE (interpret.cpp)
    PROCTAB[I].STATUS = NEVERUSED, all other fields 0 or null
    PROCTAB[0].STATUS = FULL
    PROCTAB[0].RUNPROC = MAINPROC
    PROCTAB[0].NUMPROC = 1

symbol table - first 25 elements initialized in INITCOMPILER (25 is blank)
symbols defined in program begin at 26
    struct TABREC
    {
        ALFA NAME;  // symbol name, typedef char ALFA[ALNG + 1]
        INDEX LINK;  // subscript of next declaration in the same block or 0
        OBJECTS OBJ;  // enum KONSTANT, VARIABLE, TYPE1, PROZEDURE, FUNKTION, COMPONENT, STRUCTAG
        TYPES TYP;  // type of variable or function, NOTYP, REALS, INTS, BOOLS, CHARS, ARRAYS, CHANS, RECS, PNTS, FORWARDS, LOCKS, VOIDS
        INDEX REF;  // typedef int INDEX; REF is to BTAB entry for a function
        bool NORMAL;
        int LEV;  // range 0..LMAX;
        int ADR;  // FUNKTION: CODE address
        long SIZE;  // number of words needed to store
        INDEX FREF;
        int FORLEV;
        bool PNTPARAM;
    };
    array of TMAX (defined 600) + 1
    indexed by il->INX

stack frame: size is IR.Y->TAB.REF->(BTAB.VSIZE+WORKSIZE)
    a stack frame is acquired for execution of a code block
    +0
    +1
    +2
    +3  size of frame - 1
    +4  TAB reference for function (symbol table entry)
    +5
    +6
    +7  index of process's previous stack index (previous frame ?)

Initialization of Stack

Stack is initialized with a 40 word prefix (BTAB[2].VSIZE (10) + WORKSIZE (30))
parallel stack S, RS, SLOCATION set to 0 (or 0.0), STARTMEM set to 1

first free stack block set to:
START - STKMAIN (40)
SIZE - STMAX - 40
NEXT - null

Stack prefix
[1] = 0
[2] = 0
[3] = -1
[4] = BTAB[1].LAST (invalid stack bottom index ?)
[5] = 1
[6] = STKMAIN (40)

STARTMEM[0:7] = -1

FLD[1] = 20;
FLD[2] = 4;
FLD[3] = 5;
FLD[4] = 1;


Function Call Sequence

To call a function, the caller gets a stack frame for the callee (18).  The frame has an 8 word prefix, an extension for
parameters to be passed, space for callee local variables, and a WORKSPACE-sized general purpose space for execution.
The code address of the callee function is stored in the prefix to be picked up later by opcode 19.
The stack pointer is left at the parameter extension, and the calling parameters are pushed onto the stack.  The stack
pointer is left at the beginning of the callee's local declarations.  Opcode 19 calls the function by loading its address
from the stack prefix, knowing the number of parameters and therefore the length of the parameter extension.

INSTRUCTIONS
5: unhookprcr
  if the current process has 1 or more children
    set its STATE to PRD::STATE::BLOCKED
    remove the current process as the RUNPROC from the current process's PROCESSOR
  enable sequence counting

18: getstkfrm  op2
   get a stack frame for function execution; op2 (IR.Y) is the symbol table (TAB) index of the function name
       frame has a prefix of 8 integers and is initialized as:
           stack frame for execution of a code block
           +0
           +1  function return address (PC)
           +2  DISPLAY[block-level]
           +3  process->B (function block's BTAB index)
           +4  TAB reference for function (symbol table entry)
           +5  1 reference count (freed when 0)
           +6  length of this stack frame
           +7  current stack index CURPR->T (stack top of caller)
   h1 set to frame request size, BTAB[TAB[IR.Y].REF].VSIZE + WORKSIZE (defined 30)
   h2 set to return from FINDFRAME, stack index of start of frame
   frame return not negative
       frame[7] set to process->T (save for return, caller stack top)
       process->T set to 1 below frame
       process->STACKSIZE st to frame last (last valid word from FINDFRAME)
       process->T += 8 (last word of prefix)
       S[T-4] (prefix + 3) set to frame size - 1
       S[T-3] (prefix + 4) set to symbol table reference of function
       STARTMEM from H2 to H2 + BASESIZE (defined 8) - 1 negated (corresponding to prefix)
19: callblk op2 - populate stack frame, jump to code location of function from opcode 18
   h1 set to first frame location T - op2 ( T - 7)
   h2 set to [T + 4] TAB reference of function
   h3 set to TAB[h2].LEV block level of function (MAIN 1)
   DISPLAY[h3 + 1] set to h1 (frame start)
   DISPLAY[h3 + 2] to LMAX cleared to -1
   frame[6] set to frame[3] + 1 (size of frame)
   h4 set to top of frame (last element)
   frame[1] set to process PC
   frame[2] set to DISPLAY[h3]
   frame[3] set to process->B
   frame[5] set to 1
   S[] and RS[] set to 0 from prefix to frame last
   SLOCATION[] from prefix first to frame last set to processor (process) number, tracks the
   processor owner of the corresponding stack elements
   process->B set to prefix first
   process->T set to frame last - WORKSIZE (defined 30)
   process->PC set to block ADR (first block instruction)
 67: 74 fork (and forall) instructions, new process creation
   any @ code to determine a processor number is executed before the fork and the result remains
   as stack top; code executed from that point on is executed with SEQOFF to avoid counting the fork
   overhead
   address of forked code is fork instruction + 2
   instruction following fork is a jumpseqon around code for forked block or function call
   --- incorrect needs to be rewritten ---
   continues to execute sequentially performing whatever is necessary to set up a call to the block
   executed as the forked process ending with instruction 78 (wakepar) which transfers to the
   instruction following the fork (previously skipped) which is a jumpseqon to reestablish instruction
   counting and transfer to the continuation of code following the fork, for instance looping code
   surrounding the fork
   --- ---
 74: new process creation
   noswitch false
   TIMEINC(CREATETIME)
   alloc PROCESSDESCRIPTOR
   new PC = CUR + 1
   new PID = NEXTID
   VIRTUALTIME = 0
   new copy CUR DISPLAY
   new B = CUR B (block table subscript)
   link new into active process chain with calloc ACTIVEPROCESS
   new T = FINDFRAME - 1 (one below new stack frame of WORKSIZE)
   new STACKSIZE = last new stack frame word
   new BASE = new T + 1 (first new stack frame word)
   new TIME = cur TIME
   new NUMCHILDREN = 0
   new MAXCHILDTIME = 0
   if opcode op2 != 1
     new WAKETIME = cur TIME + COMMDELAY
     if new WAKETIME > new TIME
       new STATE = DELAYED
     else
       new STATE = READY
   new FORLEVEL = cur FORLEVEL
   new READSTATUS = NONE
   new FORKCOUNT = 1
   new FORKTIME = 0
   new JOINSEM = 0
   new PARENT = cur
   new ALTPROC = -1
   new PRIORITY = LOW
   new SEQON = true
   new GROUPREP = false
   new PROCESSOR = STK[cur T]
   if new PROCESSOR > HIGHEST or < 0
     CPUCHK
   else
     if PROCTAB[new PROCESSOR].STATUS == NEVERUSED
       il USEDPROCS += 1
     PROCTAB[new PROCESSOR].STATUS = FULL
     PROCTAB[new PROCESSOR].NUMPROCS += 1
   cur T -= 1 (pop cur) lose processor number
   if new T > 0 (almost has to be)
      for up to (not incl) cur FORLEVEL
        copy S, RS, SLOCATION from cur BASE to new S BASE at new T
      if opcode is 74
        new T += 1
        new S[T] = cur S[T-2]
        new SLOCATION[T] = cur S[T-3]
        new RS[T] = new PC
        if cur S[T] + cur S[T-2] <= cur S[T-1]
          new S[T} = cur S[T] + cur S[T-2] - 1
        else
          new S[T] = cur S[T-1]
   J = 1
   beginning with new DISPLAY[J] until DISPLAY[J] == -1
     new S[DISPLAY[J] + 5] += 1
   if opcode op2 == 1
     new STATE = RUNNING
     cur STATE = BLOCKED
     new TIME = cur TIME
     new PRIORITY = HIGH
     new ALTPROC = new PROCESSOR
     new PROCESSOR = cur PROCESSOR
     PROCTAB[new PROCESSOR].RUNPROC = new
     PROCTAB[new PROCESSOR].NUMPROC += 1
   if opcode == 74
     if cur NUMCHILDREN == 0
       new MAXCHILDTIME = new TIME
 75: forall group handling
   stack expected to have
   [T] = group size (GROUPING)
   [T-1] = processes
   [T-2] = initial for index
   [T-3] = index stk loc
   CURPR->FORINDEX set to stack location of initial index value [T-2]
   InterpLocal::PS::GRPCHK if group size if less than 1
   if index [T-2] is greater than processes [T-1], pop four elements off the stack and jump to IR.Y
   else set CURPR->PRIORITY to PRD::PRIORITY::HIGH
 76: forall group increment
    stack expected to have
    [T] = group size (GROUPING)
    [T-1] = processes
    [T-2] = initial for index
    [T-3] = index stk loc
    increment index [T-2] by group size [T]
    if index [T-2] is <= processes [T-1]
      set CURPR->PC to IR.Y
    else
      pop four elements off the stack
      set CURPR->PRIORITY to PRD::PRIORITY::LOW
 78: wakepar
    if CURPR->GROUPPREP, skip execution and set CURPR->ALTPROC to -1
    otherwise set
      parent STATE to RUNNING
      parent TIME to current TIME
      in process table for current
        reduce NUMPROCS by 1
        set RUNPROC to parent
      set current WAKETIME to current TIME plus COMMDELAY
      if WAKETIME > TIME set current STATE to DELAYED else READY
      set current PROCESSOR to ALTPROC
        ALTPROC to -1
        PRIORITY to LOW
 79: findprcr automatically allocate a processor when user does not specify @
    increment the stack (STKCHK)
    search PROCTAB from 0 to HIGHESTPROCESSOR (incl) using index I, while not B1 (true if found an empty)
      if STATUS == EMPTY
        B1 = true (processor found)
      if STATUS == NEVERUSED
        if j == -1
          j = I (J tracks first NEVERUSED processor)
      if STATUS == FULL
        if NUMPROCS < H1
          H2 = I (H2 tracks FULL/RESERVED with minimum NUMPROCS)
          H1 = NUMPROCS
      if STATUS == RESERVED
        if NUMPROCS < H1
          H2 = I (H2 tracks FULL/RESERVED with minimum NUMPROCS)
          H1 = NUMPROCS + 1 (FULL favored over RESERVED)
    after search
        if B1 is true, stack top set to the first EMPTY processor
        else if J is set, stack top set to first NEVERUSED, USEDPROCS += 1
        else stack top set to H2 minimum FULL/RESERVED (assumes there must be one)
        STATUS of stack top processor set to RESERVED


   Dispatching (implemented in SLICE())

   SLICE() is potentially called at the beginning of the instruction execution loop if the global
   interpreter STATE is not BREAK, and (process switching is permitted (NOSWITCH is false) and current
   process TIME is greater than or equal CLOCK time) or current process state is not RUNNING

   All active processes are tracked on a circular ACTIVEPROCESS list.  The head of the list is ACPHEAD.
   The last process on the list is referenced by ACPTAIL and the
   last list element points to the first list element. ACPCUR references the current active process.
   Each time SLICE() is entered, ACPCUR is saved in PREV, and then moved to the next process in the chain.
   This is the next process to be considered for dispatching.

   Dispatching loop iterations are counted by COUNT.
   il->CLOCK represents circles around the dispatching loop, and is incremented by TIMESTEP (10) every time
   that SLICE() in its examination of processes to be dispatched circles the loop.  The code compares
   the current ACPCUR to ACPHEAD and when they are equal increments il->CLOCK, without regarding what
   process is pointed to by ACPHEAD.

   The dispatching algorithm checks the next process (ACPCUR) to see if it can be dispatched.

   If the next process is DELAYED and CLOCK time is greater (later) than its WAKETIME, it is set to READY
   and its TIME set to its WAKETIME.  If not, its TIME is set to CLOCK time, and DEADLOCK is set to false
   because it will become dispatchable if no other process is found. (CLOCK will ultimately become
   greater than WAKETIME)

   If the next process is RUNNING, it is dispatchable, so DEADLOCK is set false.  If CLOCK is greater
   than its TIME, it becomes the next active process (CURPR), DONE is set true to terminate the loop.

   Else if the next process is READY, it will be dispatchable, so DEADLOCK is set false. If its processor
   table entry has no RUNPROC, it becomes the next active process (CURPR). DONE is set true, and the
   processor STARTTIME is set to its VIRTIME to track slice time, its STATE is set to RUNNING and
   processor RUNPROC is set to this process.  If there is a process already (RUNPROC) on the processor,
   the processor will be switched to this process (the READY process) if the RUNPROC has received at
   least SWITCHLIMIT (50) time
   and its PRIORITY is less than or equal the READY process (ACPCUR). Switching code executes and
   the old RUNPROC's STATE becomes READY and TIMEINC reflects SWITCHTIME (5).  The READY process is
   set to RUNNING and becomes the current RUNPROC.  If the processor RUNPROC was not
   switched, the active (READY) process's TIME is set to CLOCK time.

   Else if the active process state is BLOCKED, its TIME is set to CLOCK time.

   If the active process state is SPINNING, its stack top reference's its lock variable in the stack.
   If the lock variable is 0, then DEADLOCK is false. If its TIME is less than CLOCK time, it is set to
   RUNNING and becomes CURPR.  Otherwise, it remains SPINNING and waits for the next circle around the
   dispatch loop, CLOCK will ultimately becomes greater than its TIME.  If it
   is still locked, its TIME is set to CLOCK time, so when it is unlocked it will become dispatchable.

   If the active process is TERMINATED, its PROCESSDESCRIPTOR storage and its ACTIVEPROCESS storage
   will be freed.  PREV references the process before ACPCUR in the chain, and is set to skip ACPCUR.
   If ACPHEAD == ACPCUR, it is set to ACPCUR->NEXT also.  If ACPTAIL == ACPCUR, it is set to PREV.  The
   two storage blocks can be freed, and ACPCUR becomes PREV->NEXT.

   Else if DONE has not been set to true, PREV is set to ACPCUR and ACPCUR is moved to ACPCUR->NEXT.

   The dispatching loop will iterate if DONE is still false and (it is not true that the loop COUNT has
   exceeded the maximum number of processes and DEADLOCK has not been set to false), i.e. every possible
   process has been examined and there is no dispatchable process.

   If the loop ends with DEADLOCK true, a DEADLOCK message is displayed and execution ends.

   Comments
   1. Each complete examination of all active processes without finding a dispatchable will increment the
   global CLOCK by TIMESTEP (5)
   2. Every comparison of process TIME to CLOCK is a less than (<) comparison
   3. For every time dispatchability fails on a time comparison, process TIME is set to CLOCK time so it
   will be <= when examined on the next circuit through the active process loop.


   il->SEQTIME represents approximately total instruction path time.  It is incremented every time
   TIMEINC() is called with the TIMEINC() parameter, which is most often 1, but not always
   TIMEINC(1) is called is called for every iteration of the instruction execution loop at the point
   where the next instruction to be executed is captured.  It is also called as follows:
   TIMEINC(SWITCHTIME) in SLICE() (5) when
       (VIRTIME >= STARTTIME+SWITCHLIMIT) AND
                          (RUNPROC^.PRIORITY <= ACPCUR^.PDES^.PRIORITY)
   TIMEINC(-1) on a BREAK to eliminate the count for the break
   TIMEINC(3) for instruction 19, a new block call
   TIMEINC(IR.X / 5) for instruction 23, cpystk, IR.X is the length being copied
   TIMEINC(CHANTIME) for instructions 64, 65, 71
   TIMEINC(CHANTIME) for instructions 66, 92
   TIMEINC(CREATETIME) for instructions 67, 74
   TIMEINC(CREATETIME - 1) for instructions 69, 70
   TIMEINC(-1) for instruction 81 (put FORINDEX on statck top)
   TIMEINC(IR.Y-IR.X DIV 5) for instruction 82
   TIMEINC(IR.X DIV 10) for instruction 83
   TIMEINC(-1) for instruction 84 (DUP stack top)
   TIMEINC(IR.Y DIV 5) for instructions 98, 113
   TIMEINC(-1) for instruction 106 (SEQON set to false)
   TIMEINC(-1) for instruction 107 (SEQON set to true)

   PROCESSOR Table (PROCTAB) Pascal (0..PMAX)
   anchors a BUSYLIST of first/last float values and a NEXT pointer
   processor STATUS enum STATUS {NEVERUSED, EMPTY, RESERVED, FULL}
   RUNPROC is the process (PROCESSDESCRIPTOR) running on this processor
   NUMPROC is the number of processes using this processor
   SPEED the speed of the processor, defaults to 1, can be set to random by user (VARIATION)
   VIRTIME incremented in TIMEINC
   BRKTIME incremented in TIMEINC
   PROTIME incremented in TIMEINC
   STARTIME set to start of timeslice time when process dispatched on this processor

   Initially, all entries are zeroed, with STATUS NEVERUSED and SPEED 1 (except for VARIATION)

   PROCTAB[0] STATUS = FULL, RUNPROC = MAINPROC (process 0), NUMPROC = 1

   InterpretLocal
   USEDPROCS = 1
   NEXTID = 1 (next process ID)

   HIGHESTPROCESSOR is the 0-origin PROCTAB subscript of the highest processor number given
   the ARCHITECTURE statement, eg. RING(26) set HIGHESTPROCESSOR to 25

BASICEXPRESSION Scope
    FACTOR
    TERM
    SIMPLEEXPRESSION
    BOOLEXPRESSION
    ANDEXPRESSION
    OREXPRESSION
    COMPASSIGNEXP
    ASSIGNEXPRESSION

ARCHITECTURE Processing

Compiler source processing begins with a call to BLOCK().  If the block LEVEL is 1, the top block,
i.e. the source file, is being processed.  BLOCK calls ENTERBLOCK to initialize the next entry in
the Block Table BTAB.  Then it calls OPTIONS() to process a possible ARCHITECTURE statement.  The
default TOPOLOGY is SHARED, but an ARCHITECTURE may change that.  OPTIONS sets the variables TOPOLOGY,
(dflt SHGARED), TOPDIM (dflt PMAX), and HIGHESTPROCESSOR (dflt TOPDIM - 1).  If an ARCHITECTURE
statement is present, TOPOLOGY is set to the architecture, TOPDIM is the integer operand of ARCHITECTURE
and HIGHESTPROCESSOR is computed from the architecture and 0-origined.

Version 2.2

add pop (111) instruction in VARIABLEDECLARATION to clear initialization from stack; although not
  a problem when initialization occurs in a global declaration, if declaration is within a for loop,
  initialization is done each time through the loop causing the stack to build until an overflow occurs.
  This fix was already in the Windows 2.2. version

changed stack overflow message to be more specific, from "EXPRESSION EVALUATION OVERFLOW" to
  "STACK OVERFLOW DURING EXPRESSION EVALUATION"

add support for include of .c code files (because there is no linker) and includes within includes.
  Changes made to ALTNEXTCH.
  required removing the erasure of any code generated during include processing.  Any prototype in
  an include file generated a 2 instruction sequence (jump around/return) as if the prototype were
  an empty function. At the end of processing an include, the instructions generated were erased by
  restoring the code index to that prior to the include.  But a prototype outside of an include would
  still generate the two instruction sequence, effectively a NOOP because of the jump around. Changed
  so that this sequence is no longer generated for prototype declarations. Also avoided the generation
  of a 6 (noop) instruction for the line of the prototype declaration.  Changes made to
  PROCEDUREDECLARATION and FUNCTIONDECLARATION.

  Simple Recursive Execution

 1 int fact(int n)
 2 {
 3     if (n < 2)
 4         return 1;
 5     return n * fact(n - 1);
 6 }
 7 int main()
 8 {
 9     int maindecl = 4;
 10    cout << fact(maindecl) << endl;
 11    return 0;
 12 }

  Generated code
  Line    1 int fact(int n)
     0:  10 0,21 jmp 21
  Line    2 {
     1:   6 0,0 noop
  Line    3     if (n < 2)
     2:   0 2,8 pushstkloc nosym
     3:  34 0,0 rplindfmstk
     4:  24 0,2 pushimm 2
     5:  47 0,0 cmplt
     6:  11 0,9 popjmpfalse
  Line    4         return 1;
     7:  24 0,1 pushimm 1
     8:  33 0,0 return
  Line    5     return n * fact(n - 1);
     9:   0 2,8 pushstkloc nosym
    10:  34 0,0 rplindfmstk
    11:  18 0,26 getstkfrm2 FACT
    12:   0 2,8 pushstkloc nosym
    13:  34 0,0 rplindfmstk
    14:  24 0,1 pushimm 1
    15:  53 0,0 sub
    16:  19 26,8 callblk FACT
    17:   3 1,2 movdspbas
    18:  57 0,0 times
    19:  33 0,0 return
  Line    6 }
    20:  33 0,0 return
  Line    7 int main()
    21:  10 0,39 jmp 39
  Line    8 {
    22:   6 0,0 noop
  Line    9     int maindecl = 4;
    23:   0 2,8 pushstkloc nosym
    24:  24 0,4 pushimm 4
    25:  38 0,0 stindstk
    26: 111 0,0 pop
  Line   10    cout << fact(maindecl) << endl;
    27:  89 0,0 noswitchon
    28:  18 0,26 getstkfrm2 FACT
    29:   0 2,8 pushstkloc nosym
    30:  34 0,0 rplindfmstk
    31:  19 26,8 callblk FACT
    32:   3 1,2 movdspbas
    33:  29 0,2 outint
    34:  63 0,0 outendl
    35:  90 0,0 noswitchoff
  Line   11    return 0;
    36:  24 0,0 pushimm 0
    37:  33 0,0 return
  Line   12 }
    38:  33 0,0 return
    39:  18 0,28 getstkfrm2 MAIN
    40:  19 0,7 callblk
    41:  31 0,0 end

Execution Trace

proc   0 stk     7 [    0]    0:  10 0,21 jmp 21
proc   0 stk     7 [    0]   21:  10 0,39 jmp 39
proc   0 stk     7 [    0]   39:  18 0,28 getstkfrm2 MAIN
proc   0 stk    45 [    7]   40:  19 0,7 callblk
proc   0 stk    46 [    0]   23:   0 2,8 pushstkloc nosym
proc   0 stk    47 [   46]   24:  24 0,4 pushimm 4
proc   0 stk    48 [    4]   25:  38 0,0 stindstk
proc   0 stk    47 [    4]   26: 111 0,0 pop
proc   0 stk    46 [    4]   27:  89 0,0 noswitchon
proc   0 stk    46 [    4]   28:  18 0,26 getstkfrm2 FACT
proc   0 stk    84 [   46]   29:   0 2,8 pushstkloc nosym
proc   0 stk    85 [   46]   30:  34 0,0 rplindfmstk
proc   0 stk    85 [    4]   31:  19 26,8 callblk FACT
proc   0 stk    85 [    4]    2:   0 2,8 pushstkloc nosym
proc   0 stk    86 [   85]    3:  34 0,0 rplindfmstk
proc   0 stk    86 [    4]    4:  24 0,2 pushimm 2
proc   0 stk    87 [    2]    5:  47 0,0 cmplt
proc   0 stk    86 [    0]    6:  11 0,9 popjmpfalse
proc   0 stk    85 [    4]    9:   0 2,8 pushstkloc nosym
proc   0 stk    86 [   85]   10:  34 0,0 rplindfmstk
proc   0 stk    86 [    4]   11:  18 0,26 getstkfrm2 FACT
proc   0 stk   123 [   86]   12:   0 2,8 pushstkloc nosym
proc   0 stk   124 [   85]   13:  34 0,0 rplindfmstk
proc   0 stk   124 [    4]   14:  24 0,1 pushimm 1
proc   0 stk   125 [    1]   15:  53 0,0 sub
proc   0 stk   124 [    3]   16:  19 26,8 callblk FACT
proc   0 stk   124 [    3]    2:   0 2,8 pushstkloc nosym
proc   0 stk   125 [  124]    3:  34 0,0 rplindfmstk
proc   0 stk   125 [    3]    4:  24 0,2 pushimm 2
proc   0 stk   126 [    2]    5:  47 0,0 cmplt
proc   0 stk   125 [    0]    6:  11 0,9 popjmpfalse
proc   0 stk   124 [    3]    9:   0 2,8 pushstkloc nosym
proc   0 stk   125 [  124]   10:  34 0,0 rplindfmstk
proc   0 stk   125 [    3]   11:  18 0,26 getstkfrm2 FACT
proc   0 stk   162 [  125]   12:   0 2,8 pushstkloc nosym
proc   0 stk   163 [  124]   13:  34 0,0 rplindfmstk
proc   0 stk   163 [    3]   14:  24 0,1 pushimm 1
proc   0 stk   164 [    1]   15:  53 0,0 sub
proc   0 stk   163 [    2]   16:  19 26,8 callblk FACT
proc   0 stk   163 [    2]    2:   0 2,8 pushstkloc nosym
proc   0 stk   164 [  163]    3:  34 0,0 rplindfmstk
proc   0 stk   164 [    2]    4:  24 0,2 pushimm 2
proc   0 stk   165 [    2]    5:  47 0,0 cmplt
proc   0 stk   164 [    0]    6:  11 0,9 popjmpfalse
proc   0 stk   163 [    2]    9:   0 2,8 pushstkloc nosym
proc   0 stk   164 [  163]   10:  34 0,0 rplindfmstk
proc   0 stk   164 [    2]   11:  18 0,26 getstkfrm2 FACT
proc   0 stk   201 [  164]   12:   0 2,8 pushstkloc nosym
proc   0 stk   202 [  163]   13:  34 0,0 rplindfmstk
proc   0 stk   202 [    2]   14:  24 0,1 pushimm 1
proc   0 stk   203 [    1]   15:  53 0,0 sub
proc   0 stk   202 [    1]   16:  19 26,8 callblk FACT
proc   0 stk   202 [    1]    2:   0 2,8 pushstkloc nosym
proc   0 stk   203 [  202]    3:  34 0,0 rplindfmstk
proc   0 stk   203 [    1]    4:  24 0,2 pushimm 2
proc   0 stk   204 [    2]    5:  47 0,0 cmplt
proc   0 stk   203 [    1]    6:  11 0,9 popjmpfalse
proc   0 stk   202 [    1]    7:  24 0,1 pushimm 1
proc   0 stk   203 [    1]    8:  33 0,0 return
proc   0 stk   165 [    1]   17:   3 1,2 movdspbas
proc   0 stk   165 [    1]   18:  57 0,0 times
proc   0 stk   164 [    2]   19:  33 0,0 return
proc   0 stk   126 [    2]   17:   3 1,2 movdspbas
proc   0 stk   126 [    2]   18:  57 0,0 times
proc   0 stk   125 [    6]   19:  33 0,0 return
proc   0 stk    87 [    6]   17:   3 1,2 movdspbas
proc   0 stk    87 [    6]   18:  57 0,0 times
proc   0 stk    86 [   24]   19:  33 0,0 return
proc   0 stk    47 [   24]   32:   3 1,2 movdspbas
proc   0 stk    47 [   24]   33:  29 0,2 outint
  24proc   0 stk    46 [    4]   34:  63 0,0 outendl

proc   0 stk    46 [    4]   35:  90 0,0 noswitchoff
proc   0 stk    46 [    4]   36:  24 0,0 pushimm 0
proc   0 stk    47 [    0]   37:  33 0,0 return
proc   0 stk     8 [    0]   41:  31 0,0 end


forall code generation

  forall i = 1 to 50 do
    C1[i] = A[i] + B[i];

  46:   0 2,8 pushstkloc i  // index variable stack location [T-3]
  47:  24 0,1 pushimm 1     // initial index value [T-2]
  48:  24 0,50 pushimm 50   // ending index value (processes when group size == 1) [T-1]
  49:  24 0,1 pushimm 1     // group size [T]
  50:   4 0,0 clrchnoseq    // NUMCHILDREN = 0, SEQON = false
  51:  75 0,72 forgrpT-2gtT-1jmp 72
  52:  79 0,0 findprctb     // find a processor for the process about to be created
Line   23
  53:  74 0,0 forall        // craete new process
  54:  10 0,71 jmp 71       // jump around process code
  55:   0 1,164 pushstkloc C1  // process code push array location
  56:  73 2,8 pushprcr
  57:  21 0,4 pushaelstkloc C1  // C1[i] location
  58:   0 1,8 pushstkloc A
  59:  73 2,8 pushprcr
  60:  21 0,1 pushaelstkloc A   // A[i] location
  61:  34 0,0 pushind           // A[i] value
  62:   0 1,60 pushstkloc B
  63:  73 2,8 pushprcr
  64:  21 0,2 pushaelstkloc B   // B[i] location
  65:  34 0,0 pushind           // B[i] value
  66:  52 0,0 add               // A[i] + B[i]
  67:  38 0,0 stindstk          // store in C1[i]
  68: 111 0,0 pop               // pop C1[i] location
  69: 104 55,0 ltincr[T-1]jmp 55
  70:  70 0,0 procend --child
  71:  76 0,52 incrT-2ltT-1jmp 52 // incr index by group size, jump if more to be started
  72:   5 0,0 unhookprcr

In order to implement forall, it is necessary to create a closure of the forall index, as in languages
with functional-programming features, such as Clojure, Javascript, and Python.  As soon as a
new process is created from the forall instruction execution, that process (or statement) is
dispatchable.  However, if it doesn't get a chance to execute before the parent process continues the
forall loop, the forall index's value will change as the loop continues to execute.  The value of the
forall index at the time of child process creation has to be captured and saved for the child process
so that when it is dispatched, the value will be available, even if the forall loop has continued to
execute and has changed the index value.  The current design relies on a stack that is parallel to the
main stack but is almost unused (SLOCATION), except for forall.  Without going into too much detail,
the SLOCATION parallel stack saves the needed closure value.  Whenever the forall index is referenced
within the child process scope, a special interpreter instruction is used to pull the value from
SLOCATION instead of from the parent process scope.  A field in the process descriptor structure, the
structure that describes an executing process, called FORLEVEL, handles the complexity of nested
forall statements, in order to keep the closures separate.

In order to extend this idea to fork, so that a loop containing a fork will not get ahead of fork
process creation, a forked process also needs a closure.  The current design would be difficult to
extend as it already includes an exception and might require more exceptions, and fork may reference
variables other than the special forall index.  A simplifying design
would be to take the standard approach of functional programming languages and treat the variables in
a closure as additional parameters to the function/process.  In C*, parameters are local variables that
have initial values, just as in most language implementations.  The variables needed for the closure
must be captured and added to the parameter list.  In C*, this is complicated by the allowance
of a block as, in effect, an anonymous process.  The block must be completely compiled and all the
non-local references collected as closures.  This would eliminated the need for SLOCATION which is a
large memory overhead for the current closure implementation. It would also simplify the programmer's
view of C* process creation, and make the difference between forall and fork just one of simplifying
the implementation of increased granularity.


Interactive Commands

GETVAR()
  prompt for process number
  call NUM() to read and convert number (negative return, err out)
  if not INITFLAG (program run) err out
  if process number == 0
    KDES set to HEAD process descriptor
  else
    find matching active PDES (state not TERMINATED) and set KDES
    otherwise err out
  prompt for variable name and read name (err out if bad variable name)
  in KDES->DISPLAY, search last to first, find highest entry not equal to -1
  copy variable name to symbol table 0'th entry NAME
  starting at DISPLAY index I previously found loop
    if I > 1
      VAL = DISPLAY[I] // stack base of I'th level in DISPLAY
      INX = value of stack base + 4 (TAB reference to function at this level)
      access BTAB[function TAB entry.REF].LAST to get TAB subscript of last variable declaration at this level
    else
      use BTAB[2].LAST // global declarations
    search the symbol table TAB for the variable name (using .LINK field)
    if the variable is not found, the search descends a DISPLAY level and continues
    finally if the variable is not found by DISPLAY level 1, the builtin name MPI_BUFFER is checked
    if the variable is not found, err out
    pickup the variable's DISPLAY level
    pickup the variable's TYP, REF, and OBJ from the symbol table (TAB)
    if the OBJ type is not KONSTANT or VARIABLE, err out
    find the ADR of the variable (local in stack) by:
    if OBJ type is VARIABLE
      DISPLAY[LEVEL] (stack base) + TAB[variable].ADR (offset within stack frame) is stack address
      if TAB[variable].NORAML is not true, on elevel of indirectness is applied
      if TAB[variable].TYP is INTS, REALS, BOOLS, CHARS
    else
      for KONSTANT ADR is TAB[variable].ADR

</pre>




















