## Name of the functions in different calling convention.

When we use the 32-bit libraries generated with the different calling conventions, we may find several errors, to solve many of the errors we must know the name of the functions within the library, to know the name of the functions within the dynamic link library, we have used the application "DLL Export Viewer", you can download this application for 32bits and 64bits [here](https://www.nirsoft.net/utils/dll_export_viewer.html).

**List of functions** found within the dynamic link library with their respective names for both 32 bits and 64 bits in various calling convention.

**NOTE:** In the new 64-bit operating systems an attempt is made to implement a standardization of application binary interfaces (ABI’s). In 64bits architecture, the calling convention of __stdcall __fastcall, __thiscall and others, are ignored and use their own, more information check the official microsoft documentation [here](https://docs.microsoft.com/en-us/cpp/build/x64-calling-convention?view=vs-2019).
<table class="tg">
  <tr>
    <th class="tg-c3ow">Function Name<br></th>
    <th class="tg-c3ow">Calling Convention</th>
    <th class="tg-c3ow">X86</th>
    <th class="tg-c3ow">X64</th>
  </tr>
  <tr>
    <td class="tg-c3ow" rowspan="3">int openMemory(char *nomMemory, int typeMemory);<br></td>
    <td class="tg-0pky">__fastcall</td>
    <td class="tg-0pky">@openMemory@8<br></td>
    <td class="tg-c3ow" rowspan="3">openMemory</td>
  </tr>
  <tr>
    <td class="tg-0pky">__stdcall</td>
    <td class="tg-0pky">openMemory@8</td>
  </tr>
  <tr>
    <td class="tg-0pky">__cdecl</td>
    <td class="tg-0pky">openMemory</td>
  </tr>
  <tr>
    <td class="tg-c3ow" rowspan="3">int getInt(char *nomMemory, int position);</td>
    <td class="tg-0pky">__fastcall</td>
    <td class="tg-0pky">@getInt@8</td>
    <td class="tg-c3ow" rowspan="3">getInt</td>
  </tr>
  <tr>
    <td class="tg-0pky">__stdcall</td>
    <td class="tg-0pky">getInt@8</td>
  </tr>
  <tr>
    <td class="tg-0pky">__cdecl</td>
    <td class="tg-0pky">getInt</td>
  </tr>
  <tr>
    <td class="tg-c3ow" rowspan="3">void setInt(char *nomMemory, int position,int value);</td>
    <td class="tg-0pky">__fastcall</td>
    <td class="tg-0pky">@setInt@12</td>
    <td class="tg-c3ow" rowspan="3">setInt</td>
  </tr>
  <tr>
    <td class="tg-0pky">__stdcall</td>
    <td class="tg-0pky">setInt@12</td>
  </tr>
  <tr>
    <td class="tg-0pky">__cdecl</td>
    <td class="tg-0pky">setInt</td>
  </tr>
  <tr>
    <td class="tg-c3ow" rowspan="3">void setFloat(char *nomMemory, int position, float value);</td>
    <td class="tg-0pky">__fastcall</td>
    <td class="tg-0pky">@setFloat@12</td>
    <td class="tg-c3ow" rowspan="3">setFloat</td>
  </tr>
  <tr>
    <td class="tg-0pky">__stdcall</td>
    <td class="tg-0pky">setFloat@12</td>
  </tr>
  <tr>
    <td class="tg-0pky">__cdecl</td>
    <td class="tg-0pky">setFloat</td>
  </tr>
  <tr>
    <td class="tg-c3ow" rowspan="3">float getFloat(char *nomMemory, int position);</td>
    <td class="tg-0pky">__fastcall</td>
    <td class="tg-0pky">@getFloat@8</td>
    <td class="tg-c3ow" rowspan="3">getFloat</td>
  </tr>
  <tr>
    <td class="tg-0pky">__stdcall</td>
    <td class="tg-0pky">getFloat@8</td>
  </tr>
  <tr>
    <td class="tg-0pky">__cdecl</td>
    <td class="tg-0pky">getFloat</td>
  </tr>
  <tr>
    <td class="tg-c3ow" rowspan="3">void setDouble(char *nomMemory, int position, double value);</td>
    <td class="tg-0pky">__fastcall</td>
    <td class="tg-0pky">@getDouble@8</td>
    <td class="tg-c3ow" rowspan="3">getDouble</td>
  </tr>
  <tr>
    <td class="tg-0pky">__stdcall</td>
    <td class="tg-0pky">getDouble@8</td>
  </tr>
  <tr>
    <td class="tg-0pky">__cdecl</td>
    <td class="tg-0pky">getDouble</td>
  </tr>
  <tr>
    <td class="tg-c3ow" rowspan="3">double getDouble(char *nomMemory, int position);</td>
    <td class="tg-0pky">__fastcall</td>
    <td class="tg-0pky">@getDouble@8<br></td>
    <td class="tg-c3ow" rowspan="3">getDouble</td>
  </tr>
  <tr>
    <td class="tg-0pky">__stdcall</td>
    <td class="tg-0pky">getDouble@8</td>
  </tr>
  <tr>
    <td class="tg-0pky">__cdecl</td>
    <td class="tg-0pky">getDouble</td>
  </tr>
  <tr>
    <td class="tg-c3ow" rowspan="3">void setString(char *nomMemory, int position, char *str);</td>
    <td class="tg-0pky">__fastcall</td>
    <td class="tg-0pky">@setString@12</td>
    <td class="tg-c3ow" rowspan="3">setString</td>
  </tr>
  <tr>
    <td class="tg-0pky">__stdcall</td>
    <td class="tg-0pky">setString@12</td>
  </tr>
  <tr>
    <td class="tg-0pky">__cdecl</td>
    <td class="tg-0pky">setString</td>
  </tr>
  <tr>
    <td class="tg-c3ow" rowspan="3">void getString(char *nomMemory, int position, char *str);</td>
    <td class="tg-0pky">__fastcall</td>
    <td class="tg-0pky">@getString@12</td>
    <td class="tg-c3ow" rowspan="3">getString</td>
  </tr>
  <tr>
    <td class="tg-0pky">__stdcall</td>
    <td class="tg-0pky">getString@12</td>
  </tr>
  <tr>
    <td class="tg-0pky">__cdecl</td>
    <td class="tg-0pky">getString</td>
  </tr>
  <tr>
    <td class="tg-c3ow" rowspan="3">void getStringMatlab(char *nomMemory, int position, char **str);</td>
    <td class="tg-0pky">__fastcall</td>
    <td class="tg-0pky">@getStringMatlab@12</td>
    <td class="tg-0pky" rowspan="3">getStringMatlab</td>
  </tr>
  <tr>
    <td class="tg-0pky">__stdcall</td>
    <td class="tg-0pky">getStringMatlab@12</td>
  </tr>
  <tr>
    <td class="tg-0pky">__cdecl</td>
    <td class="tg-0pky">getStringMatlab</td>
  </tr>
  <tr>
    <td class="tg-c3ow" rowspan="3">int createMemory(char *nomMemory, int quantity, int type);</td>
    <td class="tg-0pky">__fastcall</td>
    <td class="tg-0pky">@createMemory@12</td>
    <td class="tg-c3ow" rowspan="3">createMemory</td>
  </tr>
  <tr>
    <td class="tg-0pky">__stdcall</td>
    <td class="tg-0pky">createMemory@12</td>
  </tr>
  <tr>
    <td class="tg-0pky">__cdecl</td>
    <td class="tg-0pky">createMemory</td>
  </tr>
  <tr>
    <td class="tg-c3ow" rowspan="3">void freeMemories();</td>
    <td class="tg-0pky">__fastcall</td>
    <td class="tg-0pky">@freeMemories@0</td>
    <td class="tg-c3ow" rowspan="3">freeMemories</td>
  </tr>
  <tr>
    <td class="tg-0pky">__stdcall</td>
    <td class="tg-0pky">freeMemories@0</td>
  </tr>
  <tr>
    <td class="tg-0pky">__cdecl</td>
    <td class="tg-0pky">freeMemories</td>
  </tr>
  <tr>
    <td class="tg-c3ow" rowspan="3">void freeViews();</td>
    <td class="tg-0pky">__fastcall</td>
    <td class="tg-0pky">@freeViews@0</td>
    <td class="tg-c3ow" rowspan="3">freeViews</td>
  </tr>
  <tr>
    <td class="tg-0pky">__stdcall</td>
    <td class="tg-0pky">freeViews@0</td>
  </tr>
  <tr>
    <td class="tg-0pky">__cdecl</td>
    <td class="tg-0pky">freeViews</td>
  </tr>
</table>