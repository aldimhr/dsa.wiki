Hello, C!

# Intro
  Tulisan ini dibuat berdasarkan sumber-sumber berikut:
  - The ANSI C Programming Language by Brian W. Kernighan & Denis M. Ritchie (book)

# Overview
  Sama seperti ketika belajar bahasa pemrograman yang lain, pertama kali yang umum dilakukan adalah mencetak string
  "Hello, world!" ke layar, di C kita bisa menulis kode sepert ini [hello.c](https://github.com/aldimhr/dsa/blob/main/bahasa_c/hello.c)

  Selanjutnya, kita perlu compile kode C kita ke dalam bentuk file yang bisa dijalankan dengan cara menjalankan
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
  > `code -> compile -> executable file -> output`. Proses ini akan dibahas lebih detail di bagian yang lain.

  Pertama kita bahas dulu kode yang sudah dibuat sebelumnya, dibaris paling atas ada `#include <stdio.h>`, ini adalah
  cara bahasa C untuk memuat library standard input/output.
  
  Baris ke 3 ada function `int main()`, ini adalah fungsi spesial, fungsi yang harus ada di setiap program C.
  Baris ke 4 dan 5 adalah badan atau isi dari function main, didalamnya terisi 1 statement, yaitu 
  `printf("Hello, world!\n");`

  `printf()` dalam program ini adalah function yang diambil dari library standar input/ouput (`#include <stdio.h>`)
  
  > Latihan
  > - Jalankan program "Hello, world!\n" di system kamu, dan hapus beberapa kode untuk melihat error yang ditampilkan
  > - Buat perubahan dalam kode misalnya mengubah `\n` dengan `\c`



# Types, Operators and Expressions

# Control Flow
# Function and Program Structure
# Pointers and Arrays
# Structures
# Input and Ouput
# The UNIX Sytem Interface
