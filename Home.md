When we have complex projects in which we must share information, we have several tools and/or interconnection technologies (Interprocess Comunication - IPC), this work offers an alternative to use Shared Memories to have access to a space with reading and writing features available to processes, threads and programs.


What you have is a shared memory manager that manages the desired memory spaces and the type of data desired, then in the same library functions are offered to access these memory spaces to be able to store or read the data.


This project was born from the idea of ​​having an exchange of information as quickly as possible and with the greatest simplicity. To achieve an exchange of data at the highest possible speed, this proposal does not offer a queue or storage of data to be consumed, but the most current value is stored and the previous one is eliminated, thus making it available to other customers only the most current data. Simplicity is achieved by having a library with the necessary functions to access the memories and work with them, ensuring that the data exchange is achieved with few lines of code.

