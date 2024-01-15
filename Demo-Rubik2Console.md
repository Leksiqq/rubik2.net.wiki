**Attention!** _This article, as well as this announcement, are automatically translated from Russian_.

# Demo:Rubik2Console

The **Rubik2Console.exe** application demonstrates the use of the **Net.Leksi.LibRubik2** library. 

It can be installed [from here](https://leksiqq.github.io/Rubik2Console/?lang=en).

When launched, a console window appears:

![run0](https://github.com/Leksiqq/rubik2.net/assets/103742789/c529d4e4-2560-4d50-8e75-56924f23ea22)

Each request is executed by calling the `go` command with the appropriate parameters. Calling without parameters displays brief help on using the parameters.
![help-en](https://github.com/Leksiqq/rubik2.net/assets/103742789/2463fe17-23e5-4043-aeab-0d6f4ea95f7f)

Calling `go /?` opens this page.

[Output of instructions for assembling a disassembled cube](#output-instructions-for-assembling-a-disassembled-cube)

[Output instructions for transition between two specified states](#output-an-instruction-to-transition-between-two-specified-states)

[Getting the target state using a given instruction](#getting-the-target-state-using-a-given-instruction)

[Reading states from file](#reading-states-from-a-file)

### Output instructions for assembling a disassembled cube

We run the `go` command with the `/s` switch, followed by a line in double quotes describing the initial state of the cube. This line must contain 24 Latin letters indicating the colors of the cells:

**b** - blue,

**g** - green,

**o** - orange,

**r** - red,

**w** - white,

**y** - yellow.

The colors must be listed in the order described here: [State](State-en).
If you use a different letter or set an order that is impossible in reality, the application will throw an error.
For ease of perception, the line may contain spaces. For example, for the state:
|![front2](https://github.com/Leksiqq/rubik2.net/assets/103742789/08ea3047-e05e-4221-aa72-576b6696aee7)|![bottom2](https://github.com/Leksiqq/rubik2.net/assets/103742789/4f3fbab7-e6d2-4f33-a3b6-07504127da0d)|![back2](https://github.com/Leksiqq/rubik2.net/assets/103742789/25b0742a-af82-42ab-bfef-0348eeb6878a)|![top2](https://github.com/Leksiqq/rubik2.net/assets/103742789/b880c310-f103-4313-8c89-c1e15a29dbb9)|![right2](https://github.com/Leksiqq/rubik2.net/assets/103742789/ec41858b-dfcf-4dd0-a119-dc20193fec8f)|![left2](https://github.com/Leksiqq/rubik2.net/assets/103742789/b1ff016b-cd02-44a9-9b48-a08c504f5cec)|
|-|-|-|-|-|-|
|Front|Bottom|Back|Top|Right|Left|

the command line will look like:

_Rubik2Console>go /s "goyg byrr bbwb gorg ywrw owyo"_

After launch, we get instructions and final state:
![run1](https://github.com/Leksiqq/rubik2.net/assets/103742789/2e3e3905-0f96-481f-b00b-10baab4c4ca3)

You can use the `/v` switch to display states after each rotation:
![run2](https://github.com/Leksiqq/rubik2.net/assets/103742789/d850c0f6-3ac3-4bc7-a46f-57ecb3074e2d)

Each rotation in the instructions is designated `<face/projection>:<rotation>`, possible options for faces and projections are described here: [Face](Face-en), for rotations here: [Spin](Spin-en). It should be noted that when we are talking about a face, we rotate the corresponding layer, and in the case of a projection, we rotate the entire cube.
For example for transition:
|![front3](https://github.com/Leksiqq/rubik2.net/assets/103742789/423bf39a-d640-45c6-9888-abed72cabdb9)|![front4](https://github.com/Leksiqq/rubik2.net/assets/103742789/853ffb18-d5d1-43eb-b9a0-fe007626b30d)|
|-|-|

You will need to rotate the `TopBottom` projection counterclockwise.
![run3](https://github.com/Leksiqq/rubik2.net/assets/103742789/8c0c608d-235c-4d2b-8b31-a95e011bee20)

### Output an instruction to transition between two specified states

In the previous section we already used this to demonstrate the reversal of the entire cube. You should use the `/ts` switch with the target state line. In this case, both states can be disassembled or both assembled, or one can be assembled and the other disassembled and vice versa.

### Getting the target state using a given instruction

The initial state is set with the `/s` key, the instruction is set with the `/is` key. Each instruction step is separated by a space and has the form `<face/projection>:<rotation>`, where <face/projection>:

**f** - `Front`,

**bo** - `Bottom`,

**ba** - `Back`,

**t** - `Top`,

**r** - `Right`,

**l** - `Left`,

**fb** - `FrontBack`,

**rl** - `RightLeft`,

**tb** - `TopBottom`.

\<rotation\>:

**>** - 90° clockwise.

**<** - 90° counterclockwise.

**v** - 180°

For example, let's perform in reverse order, that is, from last to first and changing the direction of rotation to the opposite, the instructions from the example [assembling a disassembled cube](#output-instructions-for-assembling-a-disassembled-cube):
![run4](https://github.com/Leksiqq/rubik2.net/assets/103742789/0ca83286-fddd-4d7a-a443-16e549722124)

### Reading states from a file
Instead of strings, you can pass the path to the files in which the states are recorded. To do this, instead of the `/s`, `/ts` and `/is` switches, you should use the `/f`, `/tf` and `/if` switches.

**Previously:** ([State](State-en)) **Start:** ([Review](Review))