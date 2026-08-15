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
    LAST is the TAB (symbol table) subscript of the last declaration in this block; all declarations in this
        blook can be found by starting at TAB[LAST] and following TAB.LINK to get further TAB
        subscripts until LINK is 0
    LASTPAR is the TAB index of the last parameter declaration in the block
    PSIZE maybe the STACK prefix for this block (mostly 8), may include parameters
    VSIZE is an increment to the basic STACK requirement for this block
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
    il->STHEAD allocated as first BLOCKR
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

PROCTAB cs_interpreter processor table array of PMAX (defined 1024) + 1)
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
5: waitall
  if the current process has 1 or more children
    set its STATE to PRD::STATE::BLOCKED
    remove the current process as the RUNPROC from the current process's PROCESSOR
  enable sequence counting
 9: mpiinit
    start all processors in MPIMODE, (processor 0 is already running and is the processor
    executing this instruction).  The basic sequence generated for MPI is:
    168:   9 0,0 mpiinit
    169:  18 0,162 getstkfrm2 MAIN
    170:  19 0,7 callblk
    171:  69 0,0 procend --fork
    172:  18 0,162 getstkfrm2 MAIN
    173:  19 0,7 callblk
    174:  31 0,0 end
    if the ARCHITECTURE statement specifies n processors, this instruction will start n-1 additional processors, from
    1 to HIGHESTPROCESSOR.  when the processes have been added to the list of dispatchable processes, the PC is
    incremented by 3 so that the next instruction executed by process 0 is instruction after the procend.  This begins
    executing the main() function code.  The started
    processes begin with PC == 0 which means each process ultimately returns to the mpiinit instruction, which is a
    noop for any process other than 0.  Each non-0 process then executes a call to main() which follows the mpiinit,
    so all processes are now executing the main() function code.  after returning from main(), each non-0 process will
    execute the procend instruction (fork version).  among other things, the procend instruction will increment a
    process descriptor's JOINSEM field in anticipation of a join execution, and mark the processor state TERMINATED.
    Each process gets a stack of size STKMAIN with FINDFRAME(). The process stack top is set to the last word in a
    prefix of BTAB[2].VSIZE, 8 words standard plus words to store the global variables as each process has its own
    copy of the globals.  Process STACKSIZE is the last word in the process stack, and BASE and B are both set to the
    stack base.  The stack is then initialized to 0, the matching SLOCATION extent set to the processor number and
    the real stack (RS) matching extent set to 0.0.  CODERR RS subscript is I, loop subscript is J CODERR.  The
    prefix extent of STARTMEM is negated.  CODERR STARTMEM subscript is I, loop subscript is J CODERR.
    Stack prefix is initialized to:
        S + 0 already set to 0
        S + 1 = 0;  ?? redundant
        S + 2 = 0;  ?? redundant
        S + 3 = -1;
        S + 4 = BTAB[1].LAST;
        S + 5 = 1;  ?? reference count
        S + 6 = STKMAIN;
        S + 7 already set to 0
    Process DISPLAY[1] is set to -1  ??

    The stack space from the first word after the prefix to BTAB[1].LAST (S+4) is the space reserved for global variables, which are
    initialized at the begining of main() by each started process.

    The process descriptor is initialized as:
    proc->TIME = CURPR->TIME;
    proc->STATE = PRD::STATE::READY;
    proc->FORLEVEL = CURPR->FORLEVEL;
    proc->READSTATUS = PRD::NONE;
    proc->FORKCOUNT = 1;
    proc->MAXFORKTIME = 0;
    proc->JOINSEM = 0;
    proc->PARENT = CURPR;  // process/processor 0
    proc->PRIORITY = PRD::PRIORITY::LOW;
    proc->ALTPROC = -1;
    proc->SEQON = true;
    proc->GROUPREP = false;
    proc->PROCESSOR = el.I;  // processor number (PROCTAB subscript)

    For the corresponding PROCTAB, if STATUS is NEVERUSED, local USEDPROCS is incremented, STATUS is set to FULL, and
    NUMPROC is incremented.

    In the new process descriptor, each DISPLAY entry in use from [1] is taken as a stack subscript, 5 added, and that
    stack element incremented. DISPLAY[1] is the only used element and has been set to the stack base, so prefix + 5
    is incremented leaving at it 2 after initialization

    CURPR->FORKCOUNT += 1, anbd CURPR->PC += 3 to allow process 0 to continue execution


18: getstkfrm  op2
   get a stack frame for function execution, op2 (IR.Y) is the symbol table (TAB) index of the function name
       frame has a prefix of 8 integers and is initialized as:
           stack frame for execution of a code block
           +0
           +1
           +2
           +3
           +4  TAB subscript for function (symbol table entry) (IR.Y)
           +5  1 reference count (freed when 0)
           +6  length of this stack frame
           +7  current stack index CURPR->T (stack top of frame requestor)
   h1 set to frame request size, BTAB[TAB[IR.Y].REF].VSIZE + WORKSIZE (VSIZE is the size of the stack frame's standard
   prefix (8) plus the size required for function parameters and locals; WORKSIZE is defined as 30)
   h2 set to return from FINDFRAME, stack index of start of frame
   if frame return not negative
       frame[7] set to process->T (save for return, caller stack top)
       process->T set to 1 below new frame
       process->STACKSIZE st to frame last (last valid word from FINDFRAME)
       process->T += 8 (last word of prefix)  7 (0) 6 (-1) 5(-2) 4(-3) 3(-4)
       S[T-4] (prefix + 3) set to frame size - 1
       S[T-3] (prefix + 4) set to symbol table reference of function
       STARTMEM from H2 to H2 + BASESIZE (defined 8) - 1 negated (corresponding to prefix)
       CURPR->T at return is location of last wod of prefix
19: callblk op2 - populate stack frame, jump to code location of function from opcode 18 or system function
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
   stack frame for function call
              +0
              +1  function return address (PC)
              +2  DISPLAY[block-level]
              +3  process->B (function block's BTAB index)
              +4  TAB reference for function (symbol table entry)
              +5  1 reference count (freed when 0)
              +6  length of this stack frame
              +7  current stack index CURPR->T (stack top of caller)
 21: pushaelstkloc X,Y   Array access
   array access starts by pushing the address of the array base to the stack; then the stack address of the subscript
   is pushed, and replaced by the value of the subscript.  instruction 21 accesses array table (ATAB) entry at
   index Y, field LOW, the lowest subscript of the array (1st dimension, usually 0). if the subscript i less than LOW
   or (the subscript is greater than HIGH and HIGH is greater than 0), set an array index check INXCHK.  Otherwise,
   reduce the stack pointer by 1 to the array base address (stack location), multiply (array index minus ATAB[Y].LOW) times
   ATAB[Y].ELSIZ to get the stack location of the indexed element at the stack top. in a multiply dimensioned array,
   this is the address of the base of the indexed elements in the previous dimension (1st in a 2D array). For the next
   dimension, the next subscript location is pushed, then replaced by the value, and instruction 21 is used again to
   compute the address of the indexed value(s) of the next dimension. in ATAB, subsequent dimensions immediately follow
   the first dimension in order

    189:   0 1,35 pushstkloc ACHAN  // push address of array base
    190:   0 2,8 pushstkloc ROW
    191:  34 0,0 pushind
    192:  21 0,7 pushaelstkloc
    193:   0 2,15 pushstkloc LEFT
    194:  34 0,0 pushind
    195:  21 0,8 pushaelstkloc

  Array Table
  Indx IxTyp ElTyp ERef Low High ElSz Siz
     0 NOTYP NOTYP    0   0    0    0   0
     1  INTS ARRAY    2   0    2    3   9
     2  INTS REALS    0   0    2    1   3
     3  INTS ARRAY    4   0    2    3   9
     4  INTS REALS    0   0    2    1   3
     5  INTS ARRAY    6   0    2    3   9
     6  INTS REALS    0   0    2    1   3
     7  INTS ARRAY    8   0    2    3   9   ACHAN
     8  INTS CHANS    1   0    2    1   3   ACHAN 2nd dimension
     9  INTS ARRAY   10   0    2    3   9
    10  INTS CHANS    2   0    2    1   3
    11  INTS ARRAY   12   0   -1    3   0
    12  INTS REALS    0   0    2    1   3

 31: end
   if current processor's FORKCOUNT greater than 1, set state to BLOCKED, back up program counter by 1 for
   reexecution, null the PROCTAB's RUNPROC, and decrement the FORKCOUNT by 1.
   otherwise, set the Interpreter process state PS to FIN, and set the current process state to TERMINATED
 67: 74 fork (and forall) instructions, new process creation
   any @ code to determine a processor number is executed before the fork and the result remains
   as stack top; code executed from that point on is executed with SEQOFF to avoid counting the fork
   overhead
   address of forked code is fork instruction + 2
   instruction following fork is a jumpseqon around code for forked block or function call

   NOSWITCH is set to false
   TIMEINC() incremented by CREATETIME
   allocate a process descriptor (PDES) set to proc
   proc->PC is next PC + 1 to skip jump following fork/forall
   proc->PIS is NEXTID
   initialize VIRTUALTIME to 0
   copy DISPLAY from parent process
   B set to parent process B
   allocate an ACTIVEPROCESS structure, new process added as tail
   proc->T is new process stack space of WORKSIZE - 1
   proc->STACKSIZE is last word of process stack space
   proc->BASE is stack space base
   proc->TIME is parent TIME
   proc->FORLEVEL = CURPR->FORLEVEL;
   proc->READSTATUS = PRD::READSTATUS::NONE;
   proc->FORKCOUNT = 1;
   proc->MAXFORKTIME = 0;
   proc->JOINSEM = 0;
   proc->PARENT = CURPR;
   proc->PRIORITY = PRD::PRIORITY::LOW;
   proc->ALTPROC = -1;
   proc->SEQON = true;
   proc->GROUPREP = false;
   proc->PROCESSOR = il->S[CURPR->T];
       fork/forall is executed with processor number as stack top
   For the corresponding PROCTAB, if STATUS is NEVERUSED, local USEDPROCS is incremented, STATUS is set to FULL, and
       NUMPROC is incremented. (same code for mpiinit(9))
   pop CURPR stack eliminating processor number
   if stack base is not 0 (not main() process))
       for each parent FORLEVEL > 0
           proc->T set to next word in stack prefix
           copy next parent stack prefix word address to H1
           copy parent prefix word to corresponding proc prefix word
           copy parent RS value to corresponding proc RS value
       # instructions that precede forall             stack
           81:   0 2,8 pushstkloc IX                  stack location forall index
           82:  24 0,0 pushimm 0                      initial value forall index
           83:   0 2,10 pushstkloc CT                 stack location forall limit
           84:  34 0,0 pushind                        stack value forall limit
           85:  24 0,1 pushimm 1                      stack value 1
           86:  53 0,0 sub                            forall limit - 1
           87:  24 0,2 pushimm 2                      stack grouping value
           88:   4 0,0 clrchnoseq
           89:  75 0,113 forgrpT-2gtT-1jmp 113
           90:  79 0,0 findprctb
               stack: 0   -1   -2   -3
               value: 2, lim-1, 0, ix loc
       if forall instruction
           increment proc FORLEVEL by 1
           copy forall parameters in stack -2, -1, 0, and -3 to H1, H2, H3, H4 (group, limit-1, index, index loc)
           increment proc->T (next available word in prefix) and store forall index value
           store index stack location (in parent) in corresponding SLOCATION stack position
           store proc->PC in corresponding RS stack word
           increment proc->T (next available word in prefix)
           if forall index
           # forall prefix
           0: forall index value
           1: forall


 69: procend fork
 70: procend forall
   if CURPR->FORKCOUNT > 1,
     FORKCOUNT is decremented
     process STATE is BLOCKED
     PROCTAB[procces] RUNPROC is nulled
     PC is backed up one intruction to reexecute this instruction on next dispatch
   else
     starting at top of current process's DISPLAY down to 1
       if not -1
         STACK[DISPLAY+5] is decremented and if 0
           STACK beginning at DISPLAY of length STACK[DISPLAY+6] is RELEASE'd
     if !MPI
       STACK[CURPR->BASE] for WORKSIZE is RELEASE'd
     if MPI and MPI_INIT but not MPI_FIN
       process STATE set to MPIFINCHK
     for all channels
       any channel with READER == current PID, READER is set to -1
     SEQON is set to false
     COMMDELAY for current process and parent is aquired, added to TIME and saved in R1
     with parent process
       70: forall
         NUMCHILDREN is decremented
         if MAXCHILDTIME < R1, MAXCHILDTIME is set to R1
         if NUMCHILDREN == 0
           STATE is set to DELAYED
           WAKETIME is set to MAXCHILDTIME
       69: fork
         FORKCOUNT is decremented
         if MAXFORKTIME < R1, MAXFORKTIME is set to R1

 67, 74: new process creation (fork and forall)
   stack top in entry is proctab subscript of proicessor allocation for the process to be started
   noswitch false
   TIMEINC(CREATETIME)
   alloc PROCESSDESCRIPTOR
   new PC = CUR + 1  // new proc will skip next instruction
   new PID = NEXTID  // new process ID is the next ID in sequence, PROCCHK if greater than PIDMAX
   VIRTUALTIME = 0  // parallel time initialized
   new DISPLAY copy from CUR DISPLAY from 0 to LMAX  // DISPLAY tracks stack locations
   new B = CUR B (block table subscript)
   link new PDES into active process chain with calloc ACTIVEPROCESS at tail
   new T = FINDFRAME - 1 (one below new stack frame of WORKSIZE (30))
   new STACKSIZE = last stack subscript of new stack frame
   new BASE = new T + 1 (first subscript of new stack frame)
   new TIME = cur TIME
   new NUMCHILDREN = 0
   new MAXCHILDTIME = 0
   if opcode.op2 != 1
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
   new PROCESSOR = STK[cur T] // previous instruction was findprcr, left PROCTAB subscript at stack top
   if new PROCESSOR > HIGHEST or < 0
     CPUCHK
   else
     if PROCTAB[new PROCESSOR].STATUS == NEVERUSED
       il USEDPROCS += 1
     PROCTAB[new PROCESSOR].STATUS = FULL
     PROCTAB[new PROCESSOR].NUMPROCS += 1
   cur T -= 1 (pop cur) lose PROCTAB subscript (processor number)
   if new T > 0 (failure of condition implies FINDFRAME failure))
      // following copy is for the first FORLEVEL elements of the stack prefix
      //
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
 69: fork end
 70: forall end
   if the process issuing the instruction has a fork count greater than 1, it is reduced by 1, the process state
   set to BLOCKED, its PROCTAB.runproc nulled, and its program counter backed up one to execute the instruction again
   next time the process is dispatched.  Otherwise, for each used entry (a stack base, if not -1) in its DISPLAY
   (from LMAX  to 1), the stack reference count (base + 5) is reduced by 1, and the stack is freed if the count is now
   zero.  If not in MPIMODE, the current stack frame is then freed. If in MPIMODE and the current process has been
   initialized but not finalized, the process state is set to MPIFINCHK.  Any channel whose reader is the current
   process is reset to -1.  SEQON is set to false, and the process time incremented by CREATETIME+1.  A communication
   delay is computed between the current processor and its parent processor, added to the time and captured in R1.
       70:
         parent NUMCHILDREN is reduced by one.  if parent MAXCHILDTIME is less than R1, it is set to R1.  if parent
         NUMCHILDREN is 0, parent state is DELAYED, and WAKETIME is set to MAXCHILDTIME.
       69:
         parent FORKCOUNT is decremented by 1.  if parent MAXFORKTIME is less than R1, it is set to R1.   if parent's
         JOINSEM is -1, then {if R1 is greater than parent TIME, parent WAKETIME is set to R1 and state set to DELAYED,
         otherwise state is set to READY}.  parent JOINSEM is incremented by 1.  if parent FORKCOUNT is 0, then {if
         parent MAXFORKTIME is greater than parent TIME, parent WAKETIME is set to MAXFORKTIME and state set to DELAYED,
         otherwise state is set to READY}.
   current process state is set to TERMINATED. its PROCTAB NUMPROC is decremented, and RUNPROC is nulled, if NUMPROC
     is 0, PROCTAB state is set to EMPTY.

 75: forall group handling
   stack expected to have
   [T] = group size (GROUPING)
   [T-1] = upper forall processes limit
   [T-2] = forall index
   [T-3] = index stk loc
   CURPR->FORINDEX set to stack location of initial index value [T-2]
   InterpLocal::PS::GRPCHK if group size if less than 1
   if index [T-2] is greater than limit [T-1], pop four elements off the stack and jump to IR.Y
   else set CURPR->PRIORITY to PRD::PRIORITY::HIGH
 76: forall group increment
    stack expected to have
    [T] = group size (GROUPING)
    [T-1] = processes
    [T-2] = forall index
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
 79: findprcr allocate a processor when user does not specify @ return proctab subscript in stack top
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
        if B1 is true (search found an EMPTY processor), stack top set to the first EMPTY processor
        else (search ended by exceeding HIGHESTPROCESSOR) if J is set, stack top set to first NEVERUSED, and USEDPROCS += 1
        else stack top set to H2 minimum FULL/RESERVED (assumes there must be one)
        STATUS of found processor set to RESERVED
85: join
    if current process JOINSEM is greater than 0, it is decremented
    otherwise JOINSEM is set to -1, process state is set to BLOCKED, and process's
    RUNPROC is nulled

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
     2:   0 2,8 pushstkloc N
     3:  34 0,0 pushind
     4:  24 0,2 pushimm 2
     5:  47 0,0 cmplt
     6:  11 0,9 popjmpfalse
  Line    4         return 1;
     7:  24 0,1 pushimm 1
     8:  33 0,0 return
  Line    5     return n * fact(n - 1);
     9:   0 2,8 pushstkloc N
    10:  34 0,0 pushind
    11:  18 0,26 getstkfrm2 FACT
    12:   0 2,8 pushstkloc N
    13:  34 0,0 pushind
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
    23:   0 2,8 pushstkloc MAINDECL
    24:  24 0,4 pushimm 4
    25:  38 0,0 stindstk
    26: 111 0,0 pop
  Line   10    cout << fact(maindecl) << endl;
    27:  89 0,0 noswitchon
    28:  18 0,26 getstkfrm2 FACT
    29:   0 2,8 pushstkloc MAINDECL
    30:  34 0,0 pushind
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
  Function       Code Location
  FACT               2
  MAIN              23
                    39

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
non-local references collected as closures.  This would eliminate the need for SLOCATION which is a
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

Fork Closure Design

As originally implemented, the FORK operation within a loop can be sensitive to the process dispatching
order.  If the loop index is referenced in the FORK statement body, the forked process created in the first
loop iteration may not be dispatched before the loop is iterated and the loop index incremented to its next
iteration value.  This results in some forked processes receiving incorrect values of the loop index.  In
order to correct this, references to variables that are global to the FORK statement but referenced in it
should have their value captured at the time of the FORK so that the forked statement is not affected by
subsequent changes in the globals.

 Capturing the values of variables to be referenced later is generally called "closure", and languages that
 implement "lambda functions" all have an approach to this.  The accompanying text for the C* language,
 "The Art of Parallel Programming", describes a limited closure specifically designed for nested FORALL
 statements on pages 75 and 76 where FORALL indices are captured as local to a FORALL statement block.  The
 FORK statement has no corresponding design.

 The FORALL closure design applies only to the index variable of the FORALL statement.  Each started
 process acquires a stack frame, whether it is started by FORALL or FORK. The FORALL stack frame stores the
 index closure in the first word of the frame.  For a nested FORALL (the common 2-D processing design), the
 outer index is copied into the nested process's frame and the inner index added at the second word of the
 frame.  The number of index closure levels is tracked by CURRENT_PROCESS->FORLEVEL, which supports as many
 nesting levels as needed.  The stack top starts beyond the closure variables which are thus hidden in the
 start of the stack frame.  When an index variable is referenced inside the FORALL statement body, the
 reference must be redirected from the global index stack location to the proper closure of the global
 index in the stack frame.  This is handled by opcode 73 (pushclsr) which pushes a closure value to the
 stack.  There is no corresponding opcode to store a value in a closure, so closure values are read-only.

 All declared variables are entered into the symbol table, variable TAB, an array of symbol table entries.
 A variable is referenced by its scope, represented in TAB as a scope level number and an offset in a stack
 frame.  At runtime, the variable's stack frame base is stored in the 16 element array
 CURRENT_PROCESS->DISPLAY, and selected by the variable's symbol table level number. The stack frame base
 is an integer subscript into the stack.  The offset locates the variable.  The two coordinate reference,
 level and offset, serves to locate a variable.  All contained scopes that can access the variable use this
 reference.  References to a closed instance of a variable use the actual stack address of the variable as
 an ID.  A parallel stack, SLOCATION, stores the ID of a closed variable at the same stack subscript as the
 closure subscript at the stack beginning of the frame. To locate a closure, opcode 73 compute the stack
 reference (ID) of the variable from symbol table information, then searches from 0 to FORLEVEL in SLOCATION
 for the ID, and loads from the current stack frame prefix location corresponding to the subscript of its ID
 in SLOCATION.  Thus, a closure variable can be loaded using its symbol table reference.  The use of opcode
 73 is triggered by setting the FORLEV field of the symbol table TAB to a value greater than 0.  This is set
  to non-zero within the scope of the FORK statement body and reset at the end of the FORK statement.

 FORK Closure Syntax

 The closure syntax for a FORK statement is adapted directly from the C++11 syntax for lambda closure.
 Variables to be closed are comma-separated primitive variables (not expressions), within square brackets
 following the FORK keyword.  The closure is optional.  The closure has to be captured by the end of the
 FORK instruction because the newly created process may not be immediately scheduled after the FORK
 instruction completes.  The FORK stack frame is allocated within the FORK instruction code, so the closure
 capture must be part of the FORK instruction processing. The stack locations of variables to be closed
 must be computed at run time and so are passed as stack parameters, in stack-1, stack-2, ... .  Stack top
 will be unchanged as the processor number of the FORK, either computed by the FORK (@...) expression or
 the preceding FIND_PROCESSOR instruction.  The number of closures can be passed in the unused first
 operand field of the FORK opcode 67.  The passed stack locations will allow the current values of the
 closure variables to be captured and stored in the first words of the stack frame prefix.  Stack locations
 are stored in the corresponding positions of SLOCATION as ID's of the closure variables, to be found and
 pushed by opcode 73.  All parameters are popped from the stack as part of the operation of the FORK
 opcode.  Closure variables are read-only and cannot be modified.  An attempt to change a closure variable
 within the FORK scope will produce a compile assignment error 114.  Variables of FLOAT type are stored in
 a separate stack with wider elements, and are not supported as closure types, but may be in the future.
 INT, BOOLEAN, and CHAR types can be closed.

 Sample Program

 #define PP 3
 int main()
 {
  int ix, jx, ct = PP;
  cout << "main start" << endl;
  cout << "without closure" << endl;
  for (ix = 0; ix < ct; ++ix)
  {
    fork
    {
      cout << "process " << self << endl;
      cout << " ix " << ix << endl;
    }
  }
  for (jx = 0; jx < ct; ++jx)
    join;
  cout << "with closure" << endl;
  for (ix = 0; ix < ct; ++ix)
  {
    fork [ix, ct]
    {
      cout << "process " << self << endl;
      cout << " ix " << ix << endl;
    }
  }
  for (jx = 0; jx < ct; ++jx)
    join;
  cout << "main end" << endl;
  return 0;
 }

 Sample Output

 main start
 without closure
 process    1
 ix    1
 process    2
 ix    2
 process    1
 ix    3
 with closure
 process    1
 ix    0
 process    2
 ix    1
 process    1
 ix    2
 main end


 SEQUENTIAL EXECUTION TIME: 322
 PARALLEL EXECUTION TIME: 283
 SPEEDUP:    1.14
 NUMBER OF PROCESSORS USED: 3
 TERMINATE C* SYSTEM



Potential Bugs

The design work for FORK closure uncovered a few bugs in the (Pascal) code.
exec.cpp line 929 should be il->RS^[J]
                        FOR J := H1 TO H1+STKMAIN-1 DO
                          BEGIN
                            S^[J] := 0;  SLOCATION^[J] := I;  RS^[I] := 0.0;
                          END;
exec.cpp line 932 should be il->STARTMEM[el.J] = -il->STARTMEM[el.I];
                                    for (el.J = el.H1; el.J <= el.H1 + BASESIZE - 1; el.J++) {
                                        il->STARTMEM[el.I] = -il->STARTMEM[el.I];
                                    }


FRAME+5 is used for other purposes

9: mpiinit
   1/21 in 6 word MPI stack pefix, FRAME+5 is set to 1
   2/21 each proc->DISPLAY base + 5 not equal -1 incremented (only 1 location)
   3/21 trace
19: callblk
   4/21 FRAME+5 is set to 1
32: returnv
   5/21 if FRAME+5 == 1, release frame at CURPR->B for a length of CURPR->B+6
   6/21 else decrement by 1
   7/21 trace
33: return
   8/21 if FRAME+5 == 1, release frame at CURPR->B for a length of CURPR->B+6
   9/21, 10/21 else decrement by 1
   11/21 trace
67,74: fork, forall
   12/21 each proc->DISPLAY base + 5 not equal -1 incremented (?)
   13/21 trace
69,70: procend --fork, procend --forall
   14/21, 15/21 each CURPR->DISPLAY != -1 decremented by 1
   16/21 if FRAME+5 == 0, release frame for length of frame+6
   17/21 trace
105:
   18/21 if FRAME+5 == 1 release
   19/21, 20/21 derement
   21/21 trace


Preliminary Compute Unified Device Architecture (CUDA) Enhancements for Cstar

A CUDA program is very much like a Cstar program that uses a FORALL statement to start a function on multiple
processors.  Each processor is passed slightly different parameters with the same code executed on each of the
processors, an example of single instruction, multiple device execution, or SIMD.  In GPU parlance, a single GPU core
is called a device.  CUDA also refers to a thread of execution on a device.  "device" and "thread" are used
interchangeably.  The code that comprises a thread of execution is a "kernel".  A kernel is embedded in a C program,
and indicated by the type modifier "__global__", as in:

__global__ void vectorAdd(float *a, float *b, float *c) {
    int i = threadIdx.x;
    c[i] = a[i] + b[i];
}

The parameter declarations a, b, and c are pointers to arrayed data in "device" memory, GPU memory accessible by all
devices. "threadIdx.x" is a built-in CUDA variable which provides the kernel with the index of the device on which it is
executing.  CUDA will deploy the kernel on each device being used for the computation. Each device will execute the
kernel using the subscript that is the device index to reference array values in device memory.  The above kernel
reflects an element-by-element addition of one-dimensional data, a vector addition.

The arrayed data, of any dimension, must be moved from the host processor to device memory in order to be available to
the GPU devices.  Device memory must be allocated and the allocated addresses made available to the host program.
This is done by cudaMalloc().  The arrayed data in host memory must then be copied to the GPU device memory.  This is
done by cudaMemcpy().

The kernel does not return a value, as indicated by its "void" return type.  The result of kernel computation is stored
in device memory and must be copied back to the host when complete.  This is again done by cudaMemcpy(),
moving the data in the opposite direction.

The simultaneous invocation of the kernels on the GPU is initiated by the host program CUDA-enhanced statement

 vectorAdd<<<blocksPerGrid, threadsPerBlock>>>(d_a, d_b, d_c);

The triple angle bracket tokens indicate a CUDA invocation and the symbols inside represent GPU configuration
information.  In the GPU, devices are organized into two-dimensional "blocks", and blocks are organized into
two-dimensional grids.  The configuration parameters are specific for a particular kernel.  If the above kernel
performs a vector addition of an 8-element vector, the invocation would be:

 vectorAdd<<<1, 8>>>(d_a, d_b, d_c);

The kernel needs 1 block of 8 devices to perform the parallel vector addition.

The host program does not execute beyond the CUDA invocation until the GPU completes the processing.  The host program
 can then copy the computation result from device memory to host memory with cvdaMemcpy().

To handle simulated CUDA execution, Cstar needs the following changes.

 1.  add the type modifier __global__ to signify a function that is a CUDA kernel
 2.  add the tokens <<< and >>> to signify CUDA invocation and provide configuration parameters
 3.  add cudaMalloc() (can be simulated with existing malloc() function)
 4.  add cudaMemcpy() (requires addition of memcpy to the set of Cstar stdlib functions)
 5.  provide definitions needed by CUDA in a CUDA-expected header file, cuda_runtime.h
 6.  perform CUDA invocation by starting a processor for each configured device
 7.  establish local values representing the configuration and provide them in the expected CUDA
     built-in variables without requiring declaration
 8.  pause host execution until CUDA invocation is complete
 9.  add an ARCHITECTURE GPU(a,b,c,d) statement to describe overall GPU configuration
     a - blocks per grid
     b - block rows in the grid
     c - devices (threads) per block
     d - thread rows in each block

Code for threadIdx.x = i;
Line   12
  34:   0 2,18 pushstkloc THREADIDX  // push stack address of local struct THREADIDX
  35:  24 0,0 pushimm 0              // push offset of the member X with the struct
  36:  15 0,0 addint                 // stack address of THREADIDX.X at stack top
  37:   0 2,11 pushstkloc I          // push stack address of parameter I
  38:  34 0,0 pushind                // replace stack top address of I with value of I
  39:  38 0,0 stindstk               // store stack top (I value) at stack-1 address
  40: 111 0,0 pop                    // pop

Initialization for hidden locals

CUDA Kernel Invocation

 177:   0 2,9 pushstkloc I
  178:  24 0,1 pushimm 1
  179:   0 2,8 pushstkloc N
  180:  34 0,0 pushind
  181:  24 0,1 pushimm 1
  182:   4 0,0 clrchnoseq
  183:  75 0,204 forgrpT-2gtT-1jmp 204
  184:  79 0,0 findprctb
 Line   34
  185:  74 0,1 forall
  186:  10 0,203 jmp 203
  187:  18 0,82 getstkfrm2 VECTORADD
  188:  24 0,1 pushimm 1
  189:  24 0,2 pushimm 2
  190:   0 2,14 pushstkloc D_A
  191:  34 0,0 pushind
  192:   0 2,15 pushstkloc D_B
  193:  34 0,0 pushind
  194:   0 2,16 pushstkloc D_C
  195:  34 0,0 pushind
  196:  73 2,9 pushclsr
  197:  78 0,6 wakepar
  198:  16 0,82 cudainit
  199:  19 82,13 callblk VECTORADD
  200:   3 1,2 movdspbas
  201: 104 187,1 ltincr[T-1]jmp 187,grprep
  202:  70 0,0 procend --forall
  203:  76 0,184 incrT-2ltT-1jmp 184
  204:   5 0,0 waitall                      // process 0 waits until all other processes are complete

    198:  16 0,82 cudainit
       :  10 0,xx jmp xx                    // starting process jumps around all started process calls
    199:  19 82,13 callblk VECTORADD        // started processes call kernel
    200:   3 1,2 movdspbas                  // cleanup call
    202:  70 0,0 procend --forall           // all started processes terminate here
    199:  19 82,13 callblk VECTORADD        // starting (parent) process executes kernel
    200:   3 1,2 movdspbas                  // clean up call
    204:   5 0,0 waitall                    // starting process waits for all started processes

 Design

Kernel Invocation Design 2 (fork)

    for(i = 0; i < n; ++i)
        fork
        vectorAdd<<<blocksPerGrid, threadsPerBlock>>>(d_a, d_b, d_c, i);

Line   32
 173:   0 2,9 pushstkloc I      # push &I
 174:  24 0,0 pushimm 0         # push immediate 0
 175:  38 0,0 stindstk          # store [T] in *[T-1], and pop
 176: 111 0,0 pop               # pop again (remove &I)
 177:   0 2,9 pushstkloc I      # push &I
 178:  34 0,0 pushind           # [T] = *[T]
 179:   0 2,8 pushstkloc N      # push &N
 180:  34 0,0 pushind           # [T] = *[T]
 181:  47 0,0 cmplt             # [T] < [T-1] ?
 182:  11 0,208 popjmpfalse     # if not -> 208 (end loop)
 183:  10 0,188 jmp 188         # -> 188 (1st iteration)
 184:   0 2,9 pushstkloc I      # push &I
 185: 108 1,0 incr[T]imm pre 1  # ++ *[T]
 186: 111 0,0 pop               # pop
 187:  10 0,177 jmp 177         # -> 177
Line   33
 188: 106 0,0 seqoff            # do not accumulate sequentiial time
Line   34
 189:  79 0,0 findprctb         # find available PROCTAB element (processor)
 190:  67 0,1 fork              # fork a new process (P+1)
 191:   7 0,207 jmpseqon 207    # existing process (P) continues
 192:  18 0,82 getstkfrm2 VECTORADD  # (P+1) get stack frame for VECTORADD
 193:  24 0,1 pushimm 1         # push CUDA prm1
 194:  24 0,8 pushimm 8         # push CUDA prm2
 195:   0 2,14 pushstkloc D_A   # push &D_A (1st prm)
 196:  34 0,0 pushind           # [T] = *[T]
 197:   0 2,15 pushstkloc D_B   # push &D_B (2nd prm)
 198:  34 0,0 pushind           # [T] = *[T]
 199:   0 2,16 pushstkloc D_C   # push &D_C (3rd prm)
 200:  34 0,0 pushind           # [T] = *[T]
 201:   0 2,9 pushstkloc I      # push &I (4th prm)
 202:  34 0,0 pushind           # [T] = *[T]
 203:  78 0,6 wakepar
 204:  19 82,13 callblk VECTORADD    # call kernel
 205:   3 1,2 movdspbas         # restore stack bases
 206:  69 0,0 procend --fork    # end process
 207:  10 0,184 jmp 184         # -> 184 next iteration

</pre>




















