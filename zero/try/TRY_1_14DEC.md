# Tim's first try of Pit and Pipe in full AutoCAD (Mon 14 Dec 2026, about 4:50 to 5:05 pm)

Build tried: try kit build of main 9d48eac with the TRY prefix, loaded by NETLOAD on the made-up drawing CE_TRY.dwg (D-477). Filed by the control room. Tim's words are kept as typed. The numbered list after them is the control room's reading, not his words.

## Tim's words, in the order sent

First message, with a screen picture:

"I TRY TO PUT 19.45 AND IT STOPS AT THE FULL STOP AND LOCKS THE TEXT BOX. ITS QUITE LAGGY. PIT INSERTION WORKS, GRIP WORKS AND MOVES TO NEXT AVAILABLE SPOT FOR PIT LABEL. PLACEMENT OF COVER LEVEL TEXT IS TOO FAR AWAY FROM PIT AND IT ISNT INSERTED AS MTEXT OR WITH THE ABILITY TO HAVE BACKGROUND MASK IF NEEDED AND ALSO DOESNT HAVE GRIPS LIKE WAS DISCUSSED."

Command line he pasted:

    Command: TRYPIPE
    Click the start, or [Polyline]:
    Specify the next point of the pipe or [Undo]:
    The size "900 x 450" of pit P2 is not in the office list of plan sizes, so nothing was drawn.
    Specify the next point of the pipe or [Undo]:
    The size "900 x 450" of pit P2 is not in the office list of plan sizes, so nothing was drawn.
    Specify the next point of the pipe or [Undo]: *Cancel*
    PIPE cancelled: nothing was drawn.

"I GET THIS WHEN TRYING TO DRAW A PIPE BETWEEN P1 AND P2."

"THE OVERALL UI IS BETTER BUT LAYOUT OF 2 AND 3 WINDOWS IS WEIRD AN DI CHNAGED THE GRADE AND ALL OF A SUDDEN IT JUMPED TO SOMEWHERE ELSE. TRY PIPE HAD SAME FULL STOP  WARNING ERROR BUT IT DOESNT LOCK ON DOWNSTREAM BUT LOCKS ON UPSTREAM WHY? DOWNSTREAM WORKS AS IT SHOULD . WENT TO ADD PIPE AND THIS ERROR POPPED UP. CAN YOU CHECK LOGS."

    Command: TRYPIPE
    Click the start, or [Polyline]:
    Specify the next point of the pipe or [Undo]:
    Specify the next point of the pipe or [Undo]:
    Add an inspection opening at this bend? [Yes/No] <No>: N
    Specify the next point of the pipe or [Undo]:
    pipe 1 of the run: The selected pipe kind charged cannot be drawn. Only ordinary pipes can be drawn.

"TRIED ANOTHER PIPE. INVERT TEXT CLASHES WITH PIPE, WE HAD THESE DISTANCES WORKED OUT IN LAST VERSION WHY HAVENT THEY CARRIED OVER, PIPE LINES ARE NOT HOW THEY WERE., IF I MOVE A VERTEX THEY ARENT ALL CONNECTED. LOOK AT THE MESS IN THE PHOTOS. ONCE I MOVED A PIT THE PIT LABEL NUMBER DIDNT FOLLOW PROPERLY. I DOUBLE CKLICKED ON THE PIT IT OPENED ANOTHER UI WINDOW. I EDIT IT USING TRYPT AND THE PIT LABEL DOESNT MOVE WITH SIZE CHNAGE NOR DOES THE COVER LEVEL TEXT."

    Command: TRYPIPE
    Click the start, or [Polyline]:
    Specify the next point of the pipe or [Undo]:
    Specify the next point of the pipe or [Undo]:
    Add an inspection opening at this bend? [Yes/No] <No>: N
    Specify the next point of the pipe or [Undo]:
    The size "900 x 450" of pit P1 is not in the office list of plan sizes, so nothing was drawn.
    A second point is needed. Nothing was drawn.

Second message: "INVERT TEXT HAS THE CORREECT GRIPS BUT THEYRE TOO SMALL CURRENTLY"

Third message: "SAME WITH ALL CUSTOM GRIPS"

Fourth message: "THGE ARROW SPAZZES OUT ON WEIRD SITUATIONS WITH THE CUSTOM GRIP"

Fifth message: "IT SHOULD ESSENTIALLY BLUETOOTH TO THE PIPE SO RUNNING ALPONG MOVES IT ALONG THE PIPE NO MATTER IF IT GOES AROUND THE BEND"

## What his screen picture shows (the control room's description)

A two-leg pipe (a long leg and a short leg meeting at a sharp corner) that joins neither pit, labelled "100 DIA. UPVC PIPE AT 1 IN 100 MIN." with a flow arrow; red invert texts "IL 19.00" and "IL 18.92" lying on the pipe line. A square pit at the left with an EMPTY number circle above it and "CL 5.00" well away to the upper right. The number "P1" sitting alone at the bottom middle, far from any pit. A grated pit at the right with "CL 10.00" well away to the upper right, its number circle "P2" BELOW it and an amber warning triangle beside the circle.

## The control room's reading: 3 things work, 19 faults

Works (his words): pit insertion; the grip; the pit label moving to the next available spot. "The overall UI is better."

Faults:

1. A level box will not take a decimal: typing 19.45 stops at the full stop and the box locks.
2. In the Pipe window the same happens on the UPSTREAM invert box (locks); the DOWNSTREAM box works.
3. The windows are laggy.
4. Cover level text is placed too far from the pit.
5. Cover level text is not MTEXT and has no background mask (D-406 item 6 ruled a mask and a Mask tick on every label).
6. Cover level text has no grips "like was discussed".
7. A pipe between two pits is refused: "The size "900 x 450" of pit P2 is not in the office list of plan sizes". The Pit window offered and drew that size. (Control room, reading the source: the pipe tool looks the pit's size up in a plan-size table and 900 x 450 is not found there, though it is in the pit sizes table.)
8. The layout of the second and third windows is "weird".
9. Changing the grade made the window (or what was in it) jump somewhere else.
10. Adding a pipe was refused: "The selected pipe kind charged cannot be drawn. Only ordinary pipes can be drawn." A kind that cannot be drawn was on offer, or was picked without him choosing it.
11. Invert text clashes with the pipe; the spacings worked out in the last version have not carried over.
12. The pipe lines are not drawn how they were in the last version.
13. Moving a vertex: the pipe's pieces do not all stay connected.
14. Moving a pit: its number does not follow properly (in the picture one circle is empty and "P1" sits far from its pit).
15. Double-clicking a pit opened another window (not the tool's own; which window is not yet known).
16. Changing a pit's size with TRYPT: the number and the cover level text do not move with the new size.
17. Custom grips are the right ones but too small, on the invert text and on all custom grips.
18. The flow arrow jumps about when dragged by its custom grip in some situations.
19. Wanted (his words above): the arrow stays tied to the pipe; dragging its grip slides it along the pipe, round bends too.

## What this says about the tests

On 8 Dec the board said 16 of 17 everyday faults were fixed and 14 proven in the windowless engine. Ten minutes of real use found 19 faults. The tests proved what they checked; they did not check ordinary use in the real windows. Several of these (the decimal point, lag, window layout, grip size, double-click) cannot be seen by the windowless engine at all.

Logs: the tool writes no log file. Only two small settings files were written during the try (window places and the last pit lid). There is nothing more to read than the command line Tim pasted.

Also found the same afternoon: Tim's file window (FILEDIA) was saved as off; see D-484.
