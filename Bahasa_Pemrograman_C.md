Hello, C!
https://beej.us/guide/bgc/html/split/pointers2.html#pointers2
https://beej.us/guide/bgc/html/split/pointers2.html#subtracting-pointers

# Intro
  Tulisan ini dibuat berdasarkan sumber-sumber berikut:
  - [Beej's Guide to C Programming](https://beej.us/guide/bgc/)
  - The C Programming Language by Brian W. Kernighan & Denis M. Ritchie (book)
  - Computer Systems - A Programmer's Perspective (book)

# Overview

# Hello, world!
  Sama seperti ketika belajar bahasa pemrograman yang lain, pertama kali 
  yang umum dilakukan adalah mencetak string "Hello, world!" ke layar, di 
  C kita bisa menulis kode sepert ini [hello.c](https://github.com/aldimhr/dsa/blob/main/bahasa_c/hello.c)

  Selanjutnya, kita perlu compile kode C kita ke dalam bentuk file yang 
  bisa dijalankan dengan cara execute
  command
  ```bash
  cc hello.c -o ouput
  ```
Setelah itu kita bisa menjalankan program pertama kita
  ```bash
  ./output
  ```

  Setelah dijalankan maka di terminal akan tercetak string `Hello, world!`

  > Dari proses diatas kita bisa lihat di C kita perlu melakukan beberapa 
  > step hingga kode dapat dijalankan
  > `source code -> compile -> executable object -> output`. Proses ini akan 
  > dibahas lebih detail di bagian yang lain.

  Pertama kita bahas dulu kode yang sudah dibuat sebelumnya, dibaris paling 
  atas ada `#include <stdio.h>`, ini adalah cara bahasa C untuk memuat 
  library standard input/output.
  
  Baris ke 3 ada function `int main()`, ini adalah fungsi spesial, fungsi 
  yang harus ada di setiap program C.

  Baris ke 4 dan 5 adalah badan atau isi dari function main, didalamnya 
  terisi 2 statement, yaitu 
  `printf("Hello, world!\n");` yang merupakan function call statement 
  dan `return 0;` yang merupakan return statement.

  Function seperti `printf()` bukan bagian dari bahasa C, tapi diambil dari 
  standard libarry input/output (`#include <stdio.h>`) yang normalnya bisa 
  diakses program C. 

  Perilaku `printf` sudah diatur oleh standard resmi C yaitu ANSI C. 
  Sehingga semua compiler yang mengikuti
  standard tersebut wajib membuat `printf` bekerja dengan cara yang sama.
  
  > Latihan
  > - Jalankan program "Hello, world!\n" di system kamu, dan hapus beberapa 
  > kode untuk melihat error yang ditampilkan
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

```c
int arr[4]; // inisiasi array
arr[0] = 1; // isi array di index ke-0
arr[1] = 2; // isi array di index ke-1

// baca isi array
for(int i = 0; i < 4; i++){
    printf("%d\n", arr[i]);
}
```

Ketika kita mendeklarasikan Array dalam bahasa C, kita harus memberikan
ukuran fixed.

## Array length

Bahasa C tidak menyimpan ukuran array build-in, kita bisa menghitung ukuran
array dengan build-in function `sizeof()`.

```c
int x[12];
int len = sizeof(x) / sizeof(int);
```

Tapi, kita hanya bisa melakukan perhitungan secara manual ketika berada diluar
scope. Maksudnya, kita tidak bisa menghitung argumen yang dilempar melalui
parameter sebuah function. Contohnya

```c
void foo(int x[12]){
    printf("ukuran dari x: %zu \n", sizeof(x));     // 8 bytes
    printf("ukuran dari int: %zu \n", sizeof(int)); // 4 bytes

    printf("ukuran dari array x: %zu \n", sizeof(x) / sizeof(int)); // 2
}
```

Hal ini dikarenakan ketika kita melempar argumen ke sebuah function dalam
bentuk array, sebenarnya yang ditambahkan adalah pointer ke sebuah variabel.
Pointer yang lempar ke function adalah pointer ke elemen pertama, dan itu
yang diukur oleh function `sizeof()` diatas.

Cara lain yang bisa dilakukan oleh array dengan `sizeof` adalah menghitung
ukuran array tanpa melakukan deklarasi variabel array, yaitu dengan cara
`sizeof(int [48])`.

## Array intitalizer

Kita bisa membuat array dengan fixed number.
```c
int a[5] = {1, 2, 3, 4, 5};
```

Aturannya masih sama seperti bahasa pemrograman yang lain, kita tidak bisa
menambahkan array member lebih dari yang ditentukan, dan kita bisa menulis
array member kurang dari angka yang sudah ditentukan.

```c
int a[5] = {1, 2, 4, 5, 6}; // error array member lebih dari 5
int b[5] = {1, 2, 3}; // valid, array member kurang dari 5
int c[5] = {1, 2, 3, 0, 0}; // sama seperti int b[5] diatas
```

Secara default, ketika kita mengisi array member kurang dari angka yang
sudah ditentukan, maka akan terisi 0 untuk array member yang kosong. 
Atau kita bisa menuliskan `int d[5] = {0};`, artinya, semua atau sisa dari
array member akan terisi 0.

Selain itu, kita juga bisa menentukan array member dari index yang tidak 
berurutan, misalnya kita punya variabel array dengan total 5 member,
dan kita ingin mengisi index ke-3 saja dengan angka 100 dan sisanya 0.
```c
int x[5] = {[3]=100}; // 0 0 0 100 0
```

Dengan begitu, kita bisa juga menggunakan variabel lain untuk menentukan
di index mana yang kita ingin isi, contohnya

```c
int y = 2;
int x[5] = {2, [y+1] = 100, 1}; // 0 0 2 100 1
```

## OUT OF BOUNDS

Ketika kita melakukan looping atau membaca array member lebih dari jumlah
yang sudah ditentukan, bahasa C tidak memberi tahu kita bahwa kode terjadi
error, tapi bahasa C akan menulis angka random.

```c
#include <stdio.h>

int main(void)
{
    int i;
    int a[5] = {22, 37, 3490, 18, 95};

    for (i = 0; i < 10; i++) {  // BAD NEWS: printing too many elements!
        printf("%d\n", a[i]);
    }
}
```

Nilai yang ditampilkan diluar dari angka yang sudah ditetapkan umumnya
disebut dengan `undefined behaviour`.

## Multidimensional Array

Kita bisa menambahkan banyak dimensi untuk array.
```c
int a[10];
int b[10][20];
int c[10][20][30];
```

Didalam memory akan disimpan dalam [row major order](https://en.wikipedia.org/wiki/Row-_and_column-major_order) yang artinya, dengan 2D array,
list index pertama dibentuk sebagai row, list kedua dibentuk sebagai kolom.
Misalnya
```c
int a[2][5] = {
    {1, 2, 3, 4, 5},
    {6, 7, 8, 9, 10}
}
```

kita bisa juga inititalize dengan index secara explisit
```c
int a[3][3] = {[0][0]=1, [1][1]=1, [2][2]=1};
```

jika dibentuk akan menjadi
```c
1 0 0
0 1 0
0 0 1
```

## Array dan pointer

Dalam bahasa pemrograman C, jika kita bicara dengan pointer ke array,
kita sedang membicarakan pointer ke `element pertama` dari sebuah array.

```c
int a[3] = [1, 2, 3];
int *p;

p = &a[0]; // jika kita cetak akan menampilkan elemen pertama

// hasilnya akan sama dengan

p = a;
```

## Passing single dimensional array to function
Ada 3 cara dalam menuliskan parameter dalam function yang menerima
single dimensional array.

```c
void times2(int *a, int len)
void times3(int a[], int len)
void times4(int a[5], int len)
```

Ketika parameter diatas adalah valid dan sama. Dalam penggunaannya,
jenis pertama lebih banyak digunakan.

## Passing multidimensional array to function
Bahasa C perlu tahu semua dimensi (kecuali yang pertama) jika
kita ingin melempar multidimensional array ke dalam function.
jadi kedua parameter dibawah ini sama dan valid
```c
void print_2D_array(int a[2][3]);
void print_2D_array(int a[][3]);
```

# String

# Struct
Bahasa C menyediakan sesuatu yang disebut dengan `struct`, bertujuan
untuk membungkus banyak variabel berbeda ke dalam satu tempat.
Ini sangat menguntungkan ketika kita ingin passing variabel ke dalam
function, dan berguna untuk mengorganisir data dan membuat kode lebih 
mudah untuk dibaca.

```c
struct car {
    char *name;
    float price;
    int speed;
}
```

struct biasanya ditulis di global scope, diluar semua function sehingga
struct secara global bisa diakses.

ketika kita ingin menggunakan struct, kita harus mendeklarasikan secara
utuh yaitu `struct car`, jika kita menuliskan `car` saja maka tidak akan
bekerja.

```c
struct car saturn;
```

dan sekarang kita sudah mendefinisikan variabel dengan tipe data `struct car`
dengan nama `saturn`.

untuk mengisi value, kita bisa menggunaakn dot operator (`.`).

```c
saturn.name  = "Saturn";
saturn.price = 122234.2;
saturn.speed = 123
```

## struct initializer

Selain kita melakukan inisiasi variabel lalu memasukkan valuenya secara
manual satu persatu, kita juga bisa melakukan inisiasi bersamaan dengan 
variabelnya.

```c
struct car saturn = {"Saturn", 123.4, 123}
```

Tentu dalam penulisan diatas harus sesuai dengan urutan dari struct
yang sudah didefinisikan sebelumnya. Mengatasi hal ini kita bisa melakukan
iniisiasi value struct berdasarkan namanya.

```c
struct car saturn = {.speed=123, .name="Saturn"};
```

Dengan cara diatas, kita bisa melihat bahwa value yang didefinisikan
tidak harus sesuai dengan urutan struct member, dan didefinisikan
berdasarkan nama struct member itu sendiri.

## Passing struct to function
Terdapat 2 cara untuk kita melakukan passing struct ke function
1. Passing struct.
2. Passing sebuat pointer dari struct.


pada dasarnya terdapat dua case untuk kita passing pointer ke struct:
1. Kita membutuhkan function yang bisa melakukan perubahan pada struct
yang telah ditambahkan ke function tersebut, dan perubahan tersebut
akan dikembalikan ke caller.
2. struct dalam size yang besar dan terlalu mahal untuk melakukan copy
ke stack, jadi hanya melakukan copy sebuah pointer.

Pertama jika kita ingin function melakukan return struct baru dengan value
baru.
```c
struct car {
    char *name;
    float price;
    int speed;
};

struct car update_name(struct car x, char *new_name){
    struct car new_struct; // buat struct baru untuk menampung perubahan

    new_struct.name = new_name; // update nama baru
    new_struct.price = x.price;
    new_struct.speed = x.speed;

    return new_struct; // return struct setelah perubahan
}

int main(void){
    struct car honda = {.name="Honda", .price=123.4, .speed=321};

    struct car isuzu = update_name(honda, "Isuzu");
    printf("%s\n", isuzu.name); // Isuzu
    return 0;
}
```

Kedua, jika kita ingin perubahan dilakukan secara in-place, atau dalam
kata lain kita ingin merubah struct langsung ke argumen yang dikirimkan
ke function
```c
struct car {
    char *name;
    float price;
    int speed;
};

void update_name(struct car *x, char *new_name){
    // *new_struct.name = new_name; // kode ini error

    (*new_struct).name = new_name; // update nama baru
}

int main(void){
    struct car honda = {.name="Honda", .price=123.4, .speed=321};
    update_name(&honda, "Isuzu");
    printf("%s\n", honda.name); // Isuzu
    return 0;
}
```

dalam kode diatas ada comment error ketika kita melakukan pointer
tanpa tanda kurung (`*new_struct.name`) hal ini dikarenakan pointer
tidak dapat dilakukan dengan dot operator, sehingga kita memerlukan 
tanda kurung, untuk menandakan pointer yang dimaksud hanya untuk 
struct, yaitu `new_struct` saja.

## Arrow operator
Jika sebelumnya kita memerlukan tanda kurung untuk melakukan pointer
ke sebuah struct, sebenarnya bahasa C memiliki fitur dalam menangani
hal ini, yaitu dengan arrow operator (`->`) yang digunakan untuk 
merubah value dari struct member. Dari kode diatas jika kita menggunakan
arrow operator, bisa dituliskan seperti ini

```c
void update_name(struct car *x, char *new_name){
    new_struct->name = new_name; // update nama baru
}
```

## Copying struct
```c
struct car a, b;
a = b; // copy struct
```

Copy diatas merupakan shallow copy, bukan `deep copy`. Semua field
dicopy apa adanya, termasuk pointer didalamnya.

// TODO: how to deep copy struct

# File Input and Ouput

Ketika kita melakukan apapun terkait I/O di C, kita melakukannya
melalui bagian bagian data dalam bentuk `FILE*` type. `FILE*` menyimpan
semua informasi yang dibutuhkan untuk berkomunikasi dengan I/O subsystem
misalnya, file mana yang dibuka, dimana file tersebut, dan lainnya.

Dalam dokumentasinya `FILE*` disebut dengan `stream` data dari sebuah
file atau sumber apapun. `FILE*` merupakan special case dari `stream`.
Terdapat banyak cara untuk stream data ke program lebih dari sekedar
membaca file.

Sebelum itu, kita akan melihat tiga stream yang open untuk kita dan bisa
digunakan.
|FILE* name | Description |
|---|---|
|stdin | standard input |
|stdout | standard output |
|stderr | standard error |

Sebenarnya, kita sudah menggunakan ini secara implisit. Contohnya dua call
berikut merupakan hal yang sama
```c
printf("Hello, world!");
fprintf(stdout, "Hello, world!");
```

## Reading text files

Streams secara umum dibagi menjadi dua cara: text dan binary.

Text streams dibolehkan untuk melakukan significatn transation dari data,
terutama penerjemahan baris baru ke dalam representasi yang berbeda-beda.
Text files secara logis merupakan urutan dari baris yang dipisahkan oleh
newlines, atau data yang selalu diakhiri oleh newline.

sekarang, bagaimana cara kita membaca file dengan c? lets say, kita punya
file dengan nama `hello.txt`, yang berisi `Hello, world!`.

```c
#include <stdio.h>

int main(void)
{
    FILE *fp;                      // Variable to represent open file

    fp = fopen("hello.txt", "r");  // Open file for reading

    int c = fgetc(fp);             // Read a single character
    printf("%c\n", c);             // Print char to stdout

    fclose(fp);                    // Close the file when done
}
```

Pertama kita melakukan inisiasi variabel `FILE *` untuk menampung
file yang akan dibuka menggunakan `fopen()`, didalamnya kita menambahkan
string `"r"` yang artinya kita dalam mode reading. Selain reading, ada 
juga yang lain seeprti writeing, appending dan lainnya.

Setelah itu kita menggunakan `fgetc()` function untuk mendapatkan character
dari stream.

Terakhir, kita clsoe stream menggunakan function `fclose()` ketika sudah
tidak digunakan lagi. Semua stream akan secara otomatis ditutup ketika
program exits, tapi lebih baik kita menuliskan secara explicit file apapun
setelah digunakan.

`FILE *` akan selalu mengingap dimana posisi kita didalam file. Sehingga
pemanggilan `fetgetc()` secara berulang akan mendapatkan character
selanjutnya dalam file, hingga akhir.

## End of file: EOF

Terdapat speacial character yang didefinisikan sebagai macro: EOF. 
Ini merupakan apa yang function `fgetc()` kembalikan ketika sampai pada
end of the file.

Hal ini merupakan alasan kenapa pada kode diatas hasil dari `fgetc()`
ditampung pada tipe data `int` bukan tipe data `char` karena EOF bukan
character dan valuenya diluar range dari `char`. Karena `fgetc()` perlu
untuk return any bites dan EOF, maka hal ini memerlukan tipe data
yang lebih luas sehingga bisa menyimpan value tersebut.

dengan EOF kita bisa membaca character dalam file hingga akhir
```c
#include <stdio.h>

int main(void){
  FILE *fp;                     // variable to represent open file

  fp = fopen("hello.txt", "r"); // opeing file for reading

  int c;
  while((c = fgetc(fp)) != EOF){
    printf("%c", c);            // ptint it to stdout
  }

  fclose(fp);                   // close file when done
                                
  return 0;
}
```

## Reading a line at a time

function `fgets()` digunakan untuk mengambil satu baris dalam satu waktu
dari sebuah file. Argumen yang dibutuhkan, yaitu pointer ke char buffer
untuk menampung bytes, a maximum number dari bytes yang akan dibaca, 
dan FILE * yang akan dibaca. akan mengembalikan NULL ketika mencapai 
end-of-file atau error. 

```c
#include <stdio.h>

int main(void)
{
    FILE *fp;
    char s[1024];  // Big enough for any line this program will encounter
    int linecount = 0;

    fp = fopen("quote.txt", "r");

    while (fgets(s, sizeof s, fp) != NULL) 
        printf("%d: %s", ++linecount, s);

    fclose(fp);
}
```

## Formatted input
Kita bisa melakukan formatted output menggunakan `printf()`, `fprintf()`,
juga `fscanf()`.

Tapi, sedikit catatan ketika kita akan mengguankan `scanf()`.
Penggunaan `scanf()` dapat berbahaya jika digunakan dengan input yang 
tidak terpercaya. Jika field widths tidak ditentukan dengan `%s`, berisiko
menyebabkan buffer overflow. Lebih parah lagi, konversi numerik yang tidak valid
dapat menyebabkan perikau undefined behaviour. Hal yang aman untuk dilakukan
dengan input yang untrusted adalah menggunakan `%s` dengan field width, lalu
menggunakan function seperti `strtol()` atau `strdtod()` untuk melakukan
konversi.

let say kita punya file dengan nama `whales.txt`
```txt
blue 29.9 173
right 20.7 135
gray 14.9 41
humpback 16.0 30
```

lalu kita akan formatting dari file tersebut
```c
#include <stdio.h>

int main(void)
{
    FILE *fp;
    char name[1024];  // Big enough for any line this program will encounter
    float length;
    int mass;

    fp = fopen("whales.txt", "r");

    while (fscanf(fp, "%s %f %d", name, &length, &mass) != EOF)
        printf("%s whale, %d tonnes, %.1f meters\n", name, mass, length);

    fclose(fp);
}
```

outputnya
```txt
blue whale, 173 tonnes, 29.9 meters
right whale, 135 tonnes, 20.7 meters
gray whale, 41 tonnes, 14.9 meters
humpback whale, 30 tonnes, 16.0 meters
```

function `fscanf()` akan skip leading whitespace ketika membaca file
dan return EOF di end-of-file atau error.

## Writing text file
Sama seperti membaca text stream, kita bisa menggunakan function `fgetc()`,
`fgets()` dan `fscanf()`. Untuk menulis text buffer juga terdapat 
function `fputc()`, `fputs()` dan `fprintf()`.

untuk melakukan editing atau writing ke file kita harus passing mode ke 
"w" sebagai argumen kedua. Membuka exisint file di mode "w" secara langsung
akan truncate file tersebut ke 0 bytes untuk dilakukan full overwrite.

```c
#include <stdio.h>

int main(void)
{
    FILE *fp;
    int x = 32;

    fp = fopen("output.txt", "w");

    fputc('B', fp);
    fputc('\n', fp);   // newline
    fprintf(fp, "x = %d\n", x);
    fputs("Hello, world!\n", fp);

    fclose(fp);
}
```

Anyway, karena `stdout` juga merupakan file, kita bisa ubah menjadi
`fp = stdout;` dan text yang dihasilkan akan ditampilkan di terminal.

## Binary file i/o
Binary file i/o cara kerjanya sama dengan text i/o, kecuali I/O subsystem
yang dalam binary file i/o, kita haya dapat raw stream dari bytes.

Perbedaan besarnya, saat kita membuka file, harus ditambahkan 'b' di parameter
mode. Membaca binary file, buka dengan `rb` mode. Menulis file, buka dengan
`wb` mode.

Karena ini merupakan stream bytes, dan stream dari bytes dapat berisikan NUL
character, dan NUL char merupakan end-of-string marker di C, dan jarang
orang menggunakan `fprintf()`-and-friend function untuk melakukan operasi
di binary files.

Gantinya, banyak orang menggunakan `fread()` dan `fwrite()`. Functions ini
read dan write specified number of bytes ke stream.

kode dibawah ini akan write urutan dari vyte values ke disk dalam satu waktu.

```c
#include <stdio.h>

int main(void)
{
    FILE *fp;
    unsigned char bytes[6] = {5, 37, 0, 88, 255, 12};

    fp = fopen("output.bin", "wb");  // wb mode for "write binary"!

    // In the call to fwrite, the arguments are:
    //
    // * Pointer to data to write
    // * Size of each "piece" of data
    // * Count of each "piece" of data
    // * FILE*

    fwrite(bytes, sizeof(char), 6, fp);

    fclose(fp);
}
```

untuk melihat hasilnya kita bisa menggunakan [hexdump](https://en.wikipedia.org/wiki/Hex_dump). karena ketika kita melihat di dalam text editor akan
menampilkan huruf atau char secara acak.

jika kita tampilkan menggunakan `hexdump`, maka output yang dihasilkan
```bash
❯ hexdump -C ./output.bin
00000000  05 25 00 58 ff 0c                                 |.%.X..|
00000006
```

> banyak unix system sudah membawa program `hexdump`. Jadi, kita bisa 
> menggunakan ini langsung dengan -C ("canonical") switch untuk melihat
> output yang lebih baik.
> `00000000` merupakan offset dalam file yang merupakan awal dari output.
> `05 25 00 58 ff 0c` merupakan byte values (dan ini bisa lebih panjang
> hinnga 16 bytes per line jika ada bytes lainnya didalam file). 
> dan di sebelah kanan antara pipe `|` symbol merupakan upaya terbaik
> hexdump untuk menampilkan char yang sesuai dengan bytes tersebut.
> Dalam kasus ini kita hanya mencetak data binary acak. Tapi, jika kita
> mencetak string ASCII ke file, kita akan melihat perbedaan.

selanutnya, kita akan coba untuk membaca file binary tersebut dengan
program yang berbeda. Program ini akan membuka file binary dan membacanya
(dengan mode `rb`) dan akan membaca binary dengan looping.

`fread()` memiliki fitur yang mengembalikan angka dari bytes yang dibaca,
atau 0 jika bertemu EOF.

```c
#include <stdio.h>

int main(void)
{
    FILE *fp;
    unsigned char c;

    fp = fopen("output.bin", "rb"); // rb for "read binary"!

    while (fread(&c, sizeof(char), 1, fp) > 0)
        printf("%d\n", c);

    fclose(fp);
}
```

outputnya

```bash
5
37
0
88
255
12
```

## `struct` dan Number Caveats

Didalam bahasa C kita tidak bisa menyimpan data seperti struct atau angka
langsung ke dalam file mengguankan `fwrite()` karena masalah **portabilitas**
yaitu data yang disimpan dalam satu komputer mungkin tidak dibaca dengan 
benar di komputer lain.

### `struct`: padding
Padding merupakan ruang kosong ekstra yang seringkali ditambahkan oleh 
compiler. Kenapa ada padding? karena processor komputer lebih cepat dalam
mengakses data jika data tersebut berada di alamat memory yang sejajar,
misalnya kelipatan 4 atau 8 byte.

Masalahnya setiap compiler yang berbeda atau komputer yang berbeda, bisa jadi
meletakkan padding ini ditempat yang berbeda-beda.

Akibatkan jika kita menulis langsung seperti
```c
fwrite(&struct, sizeof(struct), 1, fp);
```
maka compiler tidak hanya menulis data aslinya, tapi juga 'sampah' padding
tersebut. Jika file tersebut dibaca oleh program yang dicompile di komputer
lain, posisi datanya bisa berantakan.

### Number: endianness
Komputer memiliki cara yang berbeda dalam mengurutkan bytes dari sebuah angka
di memory, ini disebut dengan endianness.

Misalnya kita punya angka `0x1234`.
- Komputer dengan `big-endian` akan menyimpan byte paling signifikan di
sebelah kiri (12 lalu 34). Hal ini seperti kita menulis akan berurutan
dari kecil ke besar.
- Komputer dengan `little-endian` akan menyimpan byte paling tidak signifikan
di sebelah kiri (34 lalu 12). Cara ini banyak diguanakn processor modern
seperti Intel atau AMD.

Sehingga ketika kita menyimpan angka `0x1234` di komputer `little-endian`,
lalu mencoba membaca di komputer `big-endian`, bisa jadi angka tersebut
dibaca sebagai `0x3412` dan secara nilai ini jauh berbeda.

### Floating point
Meskipun banyak komputer saat ini menggunakan standard yang sama untuk
angka desimal seperti `float` atau `double`, tidak ada jaminan 100% bahwa
semua sistem menggunakan format yang sama. Menulis `float` langsung ke file
sangat berisiko jika ingin file tersebut dibuka di sistem yang berbeda.

### Serialization
Solusinya adalah dengan serialization, yaitu proses mengubah data menjadi
format yang sudah ditentuakn aturannya secara ketat, sehingga tidak peduli
compiler atau processor apa yang digunakan, hasilnya tetap sama.

Terdapat banyak serialization libarris yang bisa digunakan seperti
google's protocol buffer.

# `typedef`: Making New Types
`typedef` adalah cara untuk membuat type dengan nama baru dari types
yang ada.

Contohnya, ketika kita ingin membuat tipe data int menjadi antelope;
```c
typedef int antelop;

antelope x = 10;
```

`antelope` digunakan untuk menggantikan tipe data `int` dalam penulisannya,
meskipun kita masih bisa juga menggunakan `int` daripada `antelope` yang 
sebelumnya sudah dibuat.

selain itu, bisa juga kita menamai tipe data `int` dengan banyak nama, dengan
dispisahkan tanda koma `,`.

```c
typedef int antelope, baget, mushroom;
```

semuanya, adalah tipe data `int`.

## Scope
`typedef` umumnya ditulis di file scope atau global sehingga semua function
bisa menggunakan tipe data baru tersebut.

## `typedef` dan `struct`

kita bisa juga menamai `struct` dengan nama baru menggunakan `typedef`.
Misalnya, kita memiliki `struct animal` lalu kita ingin rename struct
tersebut dengan `animal`;

```c
struct animal {
    char *name;
    int leg_count, speed;
}

typedef struct animal animal;

struct animal y;    // valid
animal z;           // valid
```

selain itu, kita bisa menggabungkan `struct` dan `typedef` secara langsung.

```c
typedef struct animal {
    char *name;
    int leg_count, speed;
} animal;
```

cara lain bisa menggunakan anonymuous structure.

```c
typedef struct {
    char *name;
    int leg_count, speed;
} animal;
```

`struct` diatas tidak memiliki nama, dan langsung diberi alias dengan
`typedef`.

## `typedef` dan tipe data lainnya

Jika kita menggunakan `typedef` untuk tipe data yang simple seperti `int`,
akan sangat disayangkan a.k.a useless, `typedef` dibuat untuk membantu kita
membuat abstract dari tipe data sehingga kita bisa merubahkan lebih mudah
kedepannya. 

Contohnya kita memiliki `float` dibanyak tempat, dan ada concern kedepannya
akan berubah menjadi tipe data lain seperti `double` misalnya, dengan begitu
kita bisa bungkus tipe data tersebut menggunakan `typedef`.

```c
typedef float app_float;

app_float a, b, c;
```

suatu saat kita ingin merubah tipe data menjadi `long double`, jadi kita
hanya perlu merubah tipe data di `typedef` tadi

```c
typdef long double app_float;

app_float a, b, c;
```

voila! semua jadi memiliki tipe data `long double` dengan hanya merubah
satu tipe data saja.

## `typedef` dan pointer

kita bisa juga menggunakan `typedef` dengan pointer.

```c
typedef int *intptr;

int a = 10;
intptr b = 20;
```

cara ini tidak disarankan karena menyembunyikan fakta bahwa b merupakan 
pointer.

lebih disarankan untuk membuat tipe data pointer secara eksplisit.


## `typedef` dan capitalization

kita memiliki banyak cara untuk melakukan capitalization di `typedef`

```c
typedef struct {
    int x, y;
} my_point;         // lower snake case

typedef struct {
    int x, y;
} MyPoint;          // CamelCase

typedef struct {
    int x, y;
} Mypoint;          // Leading uppercase

typedef struct {
    int x, y;
} MY_POINT;         // UPPER SNAKE CASE
```

C11 specification tidak menentukan harus ditulis seperti apa atau 
harus menggunakan capitalization seperti apa.

K&R2 banyak menggunakan leading uppercase, tapi beberapa menggunakan
uppercase dan snake case dengan `_t`

seperti dalam K&R2 'ambil apapun, dan gunakan secara konsisten'.


## Array dan `typedef`

array juga memungkinkan digunakan dengan `typedef`

```c
typedef int five_ints[5];

five_ints x = {1, 2, 3, 4, 5};
```

seperti sebelumnya, hal ini akan menyembunyikan 'nature of the variable'.

## Pointer Bagian II

### Pointer Arithmetic

Kita bisa melakukan operasi matematika dengan pointer seperti penjumlahan
dan pengurangan.

Artinya, jika kita punya tipe data dengan pointer, menambahkan angka satu
akan memindahkan posisi ke memory selanjutnya.

> Penting!
> Ketika kita menambahkan atau memindahkan pointer ke memory sebelahnya
> kita harus memastikan pointer ke tempat yang valid sebelum kita melakukan
> dereference. Jika tidak, akan menghasilkan undefined atau crash.

1. Penambahan dengan pointer
Lets say, kita punya satu array

```c
int a[5] = {1, 2, 3, 4, 5};
```

Mengingat dari materi array dan pointer, bahwa array member ke 0, sama
dengan pointer ke array itu sendiri. Jika dituliskan

```c
int a[5] = {1, 2, 3, 4, 5};

int *p = &a[0];
// akan sama dengan
int *p = a;
```

Sekarang, kalo kita coba untuk print dari pointer tersebut akan menghasilkan
array member pertama yaitu 1

```c
printf("%d\n", *p); // 1
```

Ketika kita ingin mengakses member kedua dari array menggunakan pointer
kita bisa menuliskan seperti ini

```c
printf("%d\n", *(p + 1)); // 2
```

Apa yang terjadi pada kode diatas? C tahu bahwa `p` merupakan pointer ke `int`.
Jadi C tau `sizeof` dari `int` dan C tau untuk skip banyak bytes untuk
mendapatkan `int` berikutnya.

dan sebenarnya, ketika kita melakukan print pointer `p` itu sama dengan
ketika kita print `*(p + 0)`

karena angka berapapun jika ditambahkan 0 maka hasilnya angka itu sendiri,
ketika kita ingin mengambil index ke 0, maka 0 bisa diabaikan.

```c
printf("%d\n", *p); // 1
// sama dengan 
printf("%d\n", *(p + 0)); // 1
```

dan sebenarnya yang terjadi, ketika kita menambahkan angka di pointer 
dengan tipe data `int`, pointer akan menunjuk alamat memory sebesar 
`sizeof(int)` sehingga yang ditampilkan merupakan angka dari index 
selanjutnya.

### Changing pointer

sebelumnya kita bisa menambahkan integer ke pointer, sekarang kita coba
langsung merubah pointer terseubt. 

kita bisa melakukan penambahkan integer value langsung ke pointer!

lets say, kita punya array, lalu variabel pointer lainnya mengarah ke array
tersebut dan kita ingin looping array dari variabel pointer.

```c
int a[] = {1, 2, 3, 4, 5, 999}
int *p = &a[0];

while(*p != 999){
    printf("%d\n", *p);
    p++;
}
```

Ketika kita jalankan, pertama `p` akan mengarah ke item array pertama
yaitu 1, lalu kita melakukan penambahan pada variabel pointer `p` dan
akan mengarah ke items array ke 2 yaitu 2, dan akan terus berulang hingga
item array merupakan 999.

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
