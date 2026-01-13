Hello, C!
https://beej.us/guide/bgc/html/split/strings.html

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
- Preprocessing Phase.
    Di fase ini Preprocessor (cpp) akan mengubah semua source code C yang
    berawalan '#'. 

    Contohnya dalam kode hello.c adalah `#include <stdio.h>`
    akan memberitahu preprocessor untuk membaca content dari system header
    file `stdio.h` dan langsung ditambahkan ke program text.

    Output dari fase ini adalah file dengan akhiran `*.i`.

    Selain `#include`, Preprocessor directive yang umum di C adalah `#define`.

- Compilation Phase.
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

- Assembly Phase.
    Selanjutnya assembler (as) akan mengubah `hello.s` ke machine
    language instruction, dikemas dalam bentuk yang dikenal dengan
    `relocatable object program`, dan menyimpan hasilnya dalam
    `hello.o`.

- Linking Phase.
    Jika kita lihat lagi dalam kode `hello.c`, didalamnya memanggil
    `printf()` yang mana function tersebut adalah bagian dari 
    `standard c library` yang disediakan oleh standard C Compiler.

    function `printf()` ada di file terpisah yaitu `printf.o`, yang 
    mana perlu dilakukan merging dengan source code yang sudah kita 
    buat `hello.o`.

    Linker (ld) handle proses merging ini. Hasil dari merging adalah
    file `hello`, yang merupakan executable object file yang siap untuk
    diload ke memory dan diexecute system.

# Variables dan Statements
Variabel adalah tempat untuk menampung nilai.

Nilai yang ditampung oleh variabel berada di dalam memory, dan setiap
data atau nilai yang berada di memory memiliki alamatnya sendiri.

Karena alamat memory itu acak, panjang dan sulit untuk diketahui maksud
dan tujuannya, maka variabel berguna untuk agar lebih mudah dibaca oleh
manusia.

Dalam kata lain, variabel adalah tempat untuk menampung alamat memory.

## Variable Types
| Type    | Example    | C Type |
|-----------|-----------|-----------|
| Integer | 3490| int|
| Floating point | 3.14| float|
| Character (single) | 'c'| char|
| String | "Hello, ,world!"| char* |


### Boolean Types
Tipe data boolean adalah penampung data yang hanya berisi true atau false.
Pada awalnya bahasa C tidak memiliki Boolean Type, jadi angka 0 berarti false
dan angka selain 0 berarti true.

Sejak C23, tipe data boolean ditambahkan
```c
    bool x = true;
    bool y = false;
```

Jika menggunakan versi sebelum C23, harus menambahkan `#include <stdbool.h`
untuk mendapatkan hasil yang sama dengan versi C23.
```c
#include <stdio.h>
#include <stdbool.h>

int main(){
    bool x = true;
    bool y = false;
    return 0;
}
```

> Pertanyaan: kenapa di function `main` terdapat kode `return 0`?
> ini adalah `exit status program`, 0 berarti true atau sukses, 
> selain itu berarti false atau error. Contohnya, 1 adalah error 
> yang umum, 127 biasanya digunakan untuk `command not found`. Setiap 
> angka error atau false boleh ditentukan oleh program itu sendiri, 
> bukan dari bahasa c.

## Pre and Post increment dan decrement
Kita mungkin pernah atau sering menggunakan `i++` di perulangan `for`.
`i++` disebut dengan `post increment` sedangkan `++i` disebut dengan
`pre increment`.
Lalu apa bedanya, mari kita lihat kode dibawah ini

```c
int x, y;
x = 10;
y = 5 + x++;
printf("%d", y); // outpu: 15
```

```c
int x, y;
x = 10;
y = 5 + ++x;
printf("%d", y); // outpu: 16
```

post-increment akan melakukan penambahan dulu lalu melakukan increment.
Sebaliknya, untuk pre-increment akan melakukan increment dulu baru 
melakukan penambahan.


# Types, Operators and Expressions
# Control Flow
# Function
```
return_type function_name(arg_type arg_name, ...){
    // do things
    return_type return_value;
}
```

## Pass by value
Ketika kita menambahkan argumen kedalam function misalnya

```
#include <stdio.h>

int plus_one(int x){
  return x + 1;
}

int main(void){
  int i, j;

  i = 2;
  j = plus_one(i);
  printf("Hasil dari plus_one: %d, nilai i: %d\n", j, i);

  return 0;
}
```

Argumen yang diolah dalam function merupakan `copy` atau
`clone` dari value asli yang ditambahkan di parameter.

Dari function diatas bisa dilihat bahwa nilai dari `i` sama
dengan 1, dan nilai dari j sama dengan 2. Artinya argumen
yang ditambahkan di parameter tidak berubah dan akan membentuk
nilai baru yaitu yang ditampung dalam variabel `j`.

## Pass by reference
## Function prototypes
Kode akan dibaca dari atas ke bawah, jadi ketika kita memanggil
function sebelum function tersebut didefinisikan maka akan error.
Contoh ketika function `plus_one` kita pindahkan kebawah
```
int main(void){
  int i, j;

  i = 2;
  j = plus_one(i);
  printf("Hasil dari plus_one: %d, nilai i: %d\n", j, i);

  return 0;
}

int plus_one(int x){
  return x + 1;
}
```

Ketika coba dicompile, akan muncul error
```
❯ gcc -o output function.c && ./output
function.c: In function ‘main’:
function.c:9:7: error: implicit declaration of function ‘plus_one’ [-Wimplicit-function-declaration]
    9 |   j = plus_one(i);
      |       ^~~~~~~~
```

C punya yang namanya function prototypes, kita buat prototypesnya dulu
lalu kita buat detailnya dibawah function main. Jadi, setelah menggunakan
prototypes, kode tersebut bisa ditulis seperti berikut
```
int plus_one(int x);

int main(void){
  int i, j;

  i = 2;
  j = plus_one(i);
  printf("Hasil dari plus_one: %d, nilai i: %d\n", j, i);

  return 0;
}

int plus_one(int x){
  return x + 1;
}
```

Dengan begitu, error tidak ada lagi ketika melakukan compile.

## Empty Parameter List

# Pointers
Sebenarnya, pointer ini saya pernah belajar dan paham dari buku [Rust
by Blandy Orendorff & Tindall di bagian Rust Ownership](https://aldimhr.dev/blog/rust-ownership-cara-rust-mengelola-memori).

Memori, bisa diibaratkan sebagai tumpukan box yang dapat berisi angka dalam 
rentang 0-255 (1 byte atau 8 bit). Agar lebih mudah dalam mencari angka 
didalam box, di setiap box ditambahkan nilai yang unik (memory address).

Contoh dalam bahasa c, ketika kita definisikan sebuah variabel dengan nama
`x`

```c
int x = 12;
```

Artinya di dalam box berisi value 12. Lalu bagaimana untuk melihat alamat 
memory dari value 12 yang ditunjuk variabel x tersebut?

Kita bisa menggunakan ampersand (`&`) untuk melihat alamat memory yang 
ditunjuk variabel `x`.

```c
printf("Alamat memory dari variabel x: %p", &x);
```

Di komputer saya, dari kode diatas menghasilkan `0x7ffc580a4904` yang 
merupakan alamat memory yang ditunjuk oleh variabel `x`.

## Pointer type

Sekarang, pertanyaannya, bisa ga sih kalo misalnya box yang sama diakses
oleh variabel yang berbeda? bisa, yaitu menggunakan pointer yang ditulis
dengan asterisk (`*`) sebelum nama variabel dan setelah tipe data.

Katakanlah kita punya variabel yang menunjuk nilai 20 didalam box `x`.
Lalu, kita juga ingin punya variabel tapi dengan nama berbeda yaitu `y` 
menunjuk ke nilai didalam box `x`.

```c
int x = 20;
int *y = &x;
```

Dari kode diatas, variabel `int *y`  akan menyimpan alamat dari variabel `x`.
Karena kita sudah memiliki alamat, maka kita bisa baca value didalamnya, yaitu
dengan `dereferencing`.

## Dereferencing

Setelah variabel menyimpan alamat memory dari variabel lain, kita bisa melihat
valuenya dengan dereferencing yang ditulis juga dengan asterisk (`*`).

kenapa begitu? karena kalo kita coba untuk print variabel `y` saja, maka
akan berisi alamat memory.

```c
int x = 20;
int *y = &x;

printf("%p\n", y); // 0x7ffc788aea7c
```

Kalo misalnya kita ingin menampilkan valuenya, maka harus menggunakan asterisk
lagi sebelum pemanggilan variabelnya.

``` c
int x = 20;
int *y = &x;

printf("%p\n", y); // 0x7ffc788aea7c
printf("%d\n", *y); // 20
```

## Passing pointer sebagai argument

Dalam function, kita bisa menghasilkan nilai baru dengan melakukan `return`,
tapi bagaimana jika, tanpa return, tapi kita ingin merubah value dari sebuah
variabel?

Kita bisa menggunakan pointer sebagai argumen yang dikirimkan ke function.

```c
// contohnya kita memiliki function incre, yang fungsinya untuk menambah
// satu dari nilai aslinya

void incre(int *a){
    (*a)++;
}

int main(void){
    int x = 0;

    incre(&x);
    printf("%d\n", x); // 1
    incre(&x);
    printf("%d\n", x); // 2
}
```

Dari function diatas, ketika kita menambahkan pointer sebagai parameter, 
lalu kita lempar argument pointer, maka variabel aslinya akan berubah,
atau dalam kata lain, function tersebut akan merubah nilai asli dari 
variabel yang ditambahkan sebagai argumen.

## Null Pointer

Pointer dengan pointer type apapun dapat memiliki value spesial yang disebut
dengan NULL. Artinya, pointer tidak mengarah ke alamat apapun.

```c
int *p
p = NULL
```

Karena pointer tidak mengarah ke apapun, ketika kita melakukan dereferencing
maka akan terjadi undefined bahavior dan biasanya hasilnya akan crash

```c
int *p = NULL;
*p = 12;
```

# Array



# String

# Struct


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

## Parameter
Parameter merupakan variabel yang ditulis saat mendefinisikan function.

```c
int increment(a, b){
    return a+b;
}
```

`a` dan `b` dalam function `increment` merupakan parameter.

## Argument
Argument merupakan nilai atau value yang dikirim saat memanggil function.
```c
int increment(a, b){
    return a+b;
}

int main(void){
    int x = 1;
    int y = 1;

    increment(x, y);
}
```

`x` dan `y` merupakan value yang dikirimkan ke function `increment`
disebut juga dengan argument.
