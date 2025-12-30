Hello, C!

# Intro
  Tulisan ini dibuat berdasarkan sumber-sumber berikut:
  - [Beej's Guide to C Programming](https://beej.us/guide/bgc/)
  - The C Programming Language by Brian W. Kernighan & Denis M. Ritchie (book)
  - Computer Systems - A Programmer's Perspective (book)

# Overview

# Hello, world!
  Sama seperti ketika belajar bahasa pemrograman yang lain, pertama kali yang umum dilakukan adalah mencetak string
  "Hello, world!" ke layar, di C kita bisa menulis kode sepert ini [hello.c](https://github.com/aldimhr/dsa/blob/main/bahasa_c/hello.c)

  Selanjutnya, kita perlu compile kode C kita ke dalam bentuk file yang bisa dijalankan dengan cara execute
  command
  ```bash
  cc hello.c -o ouput
  ```
Setelah itu kita bisa menjalankan program pertama kita
  ```bash
  ./output
  ```

  Setelah dijalankan maka di terminal akan tercetak string `Hello, world!`

  > Dari proses diatas kita bisa lihat di C kita perlu melakukan beberapa step hingga kode dapat dijalankan
  > `source code -> compile -> executable object -> output`. Proses ini akan dibahas lebih detail di bagian yang lain.

  Pertama kita bahas dulu kode yang sudah dibuat sebelumnya, dibaris paling atas ada `#include <stdio.h>`, ini adalah
  cara bahasa C untuk memuat library standard input/output.
  
  Baris ke 3 ada function `int main()`, ini adalah fungsi spesial, fungsi yang harus ada di setiap program C.
  Baris ke 4 dan 5 adalah badan atau isi dari function main, didalamnya terisi 2 statement, yaitu 
  `printf("Hello, world!\n");` yang merupakan function call statement dan `return 0;` yang merupakan return statement.

  Function seperti `printf()` bukan bagian dari bahasa C, tapi diambil dari standard libarry input/output
  (`#include <stdio.h>`) yang normalnya bisa diakses program C. 

  Perilaku `printf` sudah diatur oleh standard resmi C yaitu ANSI C. Sehingga semua compiler yang mengikuti
  standard tersebut wajib membuat `printf` bekerja dengan cara yang sama.
  
  > Latihan
  > - Jalankan program "Hello, world!\n" di system kamu, dan hapus beberapa kode untuk melihat error yang ditampilkan
  > - Buat perubahan dalam kode misalnya mengubah `\n` dengan `\c`


# Proses Compilation
Compilation adalah proses untuk mengubah source code C ke dalam program
yang bisa dijalankan oleh operating system.

Ketika melakukan compile source code C, machine code akan terbentuk yang
terisi 0 dan 1 dan dapat dijalankan langsung oleh CPU.

C Compiler adalah program yang melakukan compilation. Salah satu compiler
untuk C adalah gcc yang sudah terinstall secara otomatis di banyak operating
system Unix-like.

Proses compilation source code C terbagi manjadi 4 fase
- Preprocessing Phase </br>
    Di fase ini Preprocessor (cpp) akan mengubah semua source code C yang
    berawalan '#'. 

    Contohnya dalam kode hello.c adalah `#include <stdio.h>`
    akan memberitahu preprocessor untuk membaca content dari system header
    file `stdio.h` dan langsung ditambahkan ke program text.

    Output dari fase ini adalah file dengan akhiran `*.i`.

    Selain `#include`, Preprocessor directive yang umum di C adalah `#define`.

- Compilation Phase </br>
    Compiler (cc1) akan mengubah text file `hello.i` menjadi text file
    `hello.s`, yang berisi assembly-language program. Contoh outputnya
    seperti ini
    ``` 
     main:
         subq   $8, %rsp
         movl   $.LC0, %edi
         call   puts
         movl   $0, %eax
         addq   $8, %rsp
         ret
    ```

- Assembly Phase </br>
    Selanjutnya assembler (as) akan mengubah `hello.s` ke machine
    language instruction, dikemas dalam bentuk yang dikenal dengan
    `relocatable object program`, dan menyimpan hasilnya dalam
    `hello.o`.

- Linking Phase </br>
    Jika kita lihat lagi dalam kode `hello.c`, didalamnya memanggil
    `printf()` yang mana function tersebut adalah bagian dari 
    `standard c library` yang disediakan oleh standard C Compiler.

    function `printf()` ada di file terpisah yaitu `printf.o`, yang 
    mana perlu dilakukan merging dengan source code yang sudah kita 
    buat `hello.o`.

    Linker (ld) handle proses merging ini. Hasil dari merging adalah
    file `hello`, yang merupakan executable object file yang siap untuk
    diload ke memory dan diexecute system.

# C Version
# Types, Operators and Expressions
# Control Flow
# Function and Program Structure
# Pointers and Arrays
# Structures
# Input and Ouput
# The UNIX Sytem Interface

# Kata Kunci
## Expression
Expression adalah potongan kode yang selalu menghasilkan nilai.
```
    // Literal
    42
    "Hello"

    // Operasi aritmatika
    1+2
    x+y

    // Perbandingan
    a>b
    a==10

    // Function call
    strlen("hello")
```

## Statement
Statement adalah perintah atau instruksi yang tidak harus menghasilkan nilai.
``` c
    // menambahkan value ke variable x
    int x = 10;

```
