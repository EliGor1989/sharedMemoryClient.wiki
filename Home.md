# Shared memory access library creation initiative
When we have complex projects in which we must share information, we have several tools and/or interconnection technologies (Interprocess Comunication - IPC), this work offers an alternative to use Shared Memories to have access to a space with reading and writing features available to processes, threads and programs.


What you have is a shared memory manager that manages the desired memory spaces and the type of data desired, then in the same library functions are offered to access these memory spaces to be able to store or read the data.


This project was born from the idea of ​​having an exchange of information as quickly as possible and with the greatest simplicity. To achieve an exchange of data at the highest possible speed, this proposal does not offer a queue or storage of data to be consumed, but the most current value is stored and the previous one is eliminated, thus making it available to other customers only the most current data. Simplicity is achieved by having a library with the necessary functions to access the memories and work with them, ensuring that the data exchange is achieved with few lines of code.

## Library Compatibility Chart
Dynamic link libraries can be compiled for both 32bits and 64bits, they also have different Calling Conventions.

When compiling libraries for 32bit windows operating system we have several options, the tests were carried out with the following calling convention, [more information here](https://docs.microsoft.com/en-us/cpp/cpp/argument-passing-and-naming-conventions?view=vs-2019).
* stdcall
* fastcall
* cdecl

In 64-bit windows operating systems the problem has already been addressed and has already been standardized so we have greater compatibility and we do not have the compatibility problem depending on the calling conventions, [more information here](https://docs.microsoft.com/en-us/cpp/build/x64-calling-convention?view=vs-2019).
* Application Binary Interface (ABI)

### Library usage tests in several programming languages
The library was compiled in the above-mentioned calling conventions and tested in the following programming languages, giving the following table of results.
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
Also this initiative to be part of a research project that works with mathematical models and augmented reality, has been tested in the following applications giving the following compatibility chart.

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
* As a result we see that in 32-bit windows operating systems the calling convention with greater compatibility is __stdcall (Since excel in its 32bits version only supports this calling convention).
The calling convention with lower compatibility is __fastcall

* In the same way in 64bit systems we can observe a complete compatibility.

* Libraries to be used in projects in programming language JAVA has its own method of library generation that works completely for both 32 bits and 64Bits.

## Recommendation
Although __stdcall is the one with the greatest compatibility (by a little), in the library generation decorators are added in the call to the functions creating modified names towards the functions, so (Unless strictly necessary) **the use of calling convention __cdecl is recommended, which retains the name of the functions.**