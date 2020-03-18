# Shared memory access library creation initiative
When having complex projects in which share information is required, several tools such as interconnection technologies, e. g., Interprocess Communication – IPC, can be used. This project offers an alternative to use Shared Memories in order to have access to a system memory space with reading and writing features available to processes, threads, and programs.


The project offers a shared memory manager that handles memory spaces and the type of data to be shared, allowing some library functions to access these memory spaces in order to write and read information with low latency. 


This project started with the insight of having an exchange of information as quickly as possible and with the greatest simplicity. To achieve an exchange of data with low latency, this proposal does not offer a queue or storage of data to be consumed, but it allows that programmed functions update a memory space replacing the previous data, thus making it available to other customers only the current information. Simplicity is achieved by having a library with simple functions to access the memories and work with them, assuring that the data exchange is achieved with few lines of code.

## Library Compatibility Chart
Dynamic link libraries can be compiled for both Windows 32-bits and Windows 64-bits, having also different Calling Conventions.

Several options are available when compiling libraries for Windows 32bits operating system. In this case, the tests were carried out with the following calling convention, [more information here](https://docs.microsoft.com/en-us/cpp/cpp/argument-passing-and-naming-conventions?view=vs-2019).
* stdcall
* fastcall
* cdecl

On the other hand, in Windows 64-bits operating system, the problem has already been addressed and standardized, so we do not have the compatibility problem depending on the calling conventions, [more information here](https://docs.microsoft.com/en-us/cpp/build/x64-calling-convention?view=vs-2019).
* Application Binary Interface (ABI)

### Library usage tests in several programming languages
TThe library was compiled in the above-mentioned calling conventions and tested in the following programming languages, giving the following table of results.
<table class="tg">
  <tr>
    <th class="tg-fymr" rowspan="2">Architecture</th>
    <th class="tg-fymr" rowspan="2">Calling Convention</th>
    <th class="tg-fymr" colspan="6">Programming Languages</th>
  </tr>
  <tr>
    <td class="tg-fymr">C</td>
    <td class="tg-fymr">C++</td>
    <td class="tg-fymr">C#</td>
    <td class="tg-fymr">Java</td>
    <td class="tg-fymr">Python</td>
    <td class="tg-fymr">Visual Basic</td>
  </tr>
  <tr>
    <td class="tg-c3ow" rowspan="3">32Bits</td>
    <td class="tg-0pky"><br>stdcall</td>
    <td class="tg-0pky">+</td>
    <td class="tg-0pky">+</td>
    <td class="tg-0pky">+</td>
    <td class="tg-0pky">-</td>
    <td class="tg-0pky">+</td>
    <td class="tg-0pky">+</td>
  </tr>
  <tr>
    <td class="tg-0pky">fastcall</td>
    <td class="tg-0pky">+</td>
    <td class="tg-0pky">+</td>
    <td class="tg-0pky">-</td>
    <td class="tg-0pky">-</td>
    <td class="tg-0pky">-</td>
    <td class="tg-0pky">-</td>
  </tr>
  <tr>
    <td class="tg-0pky">cdecl<br></td>
    <td class="tg-0pky">+</td>
    <td class="tg-0pky">+</td>
    <td class="tg-0pky">+</td>
    <td class="tg-0pky">-</td>
    <td class="tg-0pky">+</td>
    <td class="tg-0pky">+</td>
  </tr>
  <tr>
    <td class="tg-fymr">64Bits</td>
    <td class="tg-fymr">ABI</td>
    <td class="tg-0pky">+</td>
    <td class="tg-0pky">+</td>
    <td class="tg-0pky">+</td>
    <td class="tg-0pky">-</td>
    <td class="tg-0pky">+</td>
    <td class="tg-0pky">+</td>
  </tr>
  <tr>
    <td class="tg-8bgf" colspan="8">+ Supported            - Not Supported<br></td>
  </tr>
  <tr>
    <td class="tg-225a" colspan="8">Java has a separate DLL to be used</td>
  </tr>
</table>

### Library usage tests in several applications
In addition to the above languages presented, this project has been part of a research work focused on mathematical and augmented reality software. Therefore, it has been tested in the following applications giving the following compatibility chart.

<table class="tg">
  <tr>
    <th class="tg-yla0" rowspan="2">Architecture</th>
    <th class="tg-yla0" rowspan="2">Calling Convention</th>
    <th class="tg-wa1i" colspan="3">Applications</th>
  </tr>
  <tr>
    <td class="tg-yla0">Matlab</td>
    <td class="tg-yla0">Unity3D</td>
    <td class="tg-yla0">Excel</td>
  </tr>
  <tr>
    <td class="tg-nrix" rowspan="3">32Bits</td>
    <td class="tg-cly1">stdcall</td>
    <td class="tg-cly1">Not Tested</td>
    <td class="tg-cly1">Not Tested</td>
    <td class="tg-nrix">+</td>
  </tr>
  <tr>
    <td class="tg-cly1">fastcall</td>
    <td class="tg-cly1">Not Tested</td>
    <td class="tg-cly1">Not Tested<br></td>
    <td class="tg-nrix">-</td>
  </tr>
  <tr>
    <td class="tg-cly1">cdecl</td>
    <td class="tg-cly1">Not Tested</td>
    <td class="tg-cly1">Not Tested</td>
    <td class="tg-nrix">-</td>
  </tr>
  <tr>
    <td class="tg-nrix">64Btis</td>
    <td class="tg-cly1">ABI</td>
    <td class="tg-nrix">+</td>
    <td class="tg-nrix">+</td>
    <td class="tg-nrix">+</td>
  </tr>
  <tr>
    <td class="tg-nrix" colspan="5">+ Supported&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- Not Supported</td>
  </tr>
</table>

## Library compatibility results
* As a result, it is seen that in 32-bit Windows operating systems the calling convention with greater compatibility is __stdcall (Since Excel in its 32bits version only supports this calling convention). The calling convention with lower compatibility is __fastcall

* In the same way, in 64bit systems, complete compatibility is observed.

* Libraries to be used in programming language JAVA has its own method of library generation that works completely for both 32-bits and 64-bits.

## Recommendation
Although __stdcall is the one with the greatest compatibility (by a little), in the library generation decorators are added in the call to the functions creating modified names towards the functions, you can check the names of the functions depending on the calling convention [here](https://github.com/EliGor1989/sharedMemoryClient/wiki/Annexes#name-of-the-functions-in-different-calling-convention), so (Unless strictly necessary) **the use of calling convention __cdecl is recommended, which retains the name of the functions.**