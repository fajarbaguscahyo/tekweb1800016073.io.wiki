Welcome to the tekweb1800016073.io wiki!

1. Installasi angular
Hal pertama adalah melakukan installasi nodeJs dan angular, untuk proses installasi sudah dibahas pada bagian sebelumnya, bisa dilihat pada link wiki berikut, Installasi NodeJs dan Installasi Angular.

2. Membuat project baru
Setelah melakukan proses installasi, selanjutnya kita buat project baru dengan menuliskan perintah berikut pada cmd / git bash / terminal.

ng new buku-alamat
Kemudian kita pilih CSS sebagai file untuk mengatur tampilannya. 
![tk1](https://user-images.githubusercontent.com/62321614/80194821-27fd5280-8645-11ea-8641-240c43b8b7eb.PNG)
Kita tunggu proses installasi sampai selesai, jika sudah selesai maka kita akan melihat log tampilan seperti ini pada cmd.

![tk2](https://user-images.githubusercontent.com/62321614/80194839-2fbcf700-8645-11ea-9faa-b208717a2720.PNG)
3. Memasang template
Kita akan menggunakan material design dari google sebagai komponen UI dari aplikasi yang akan kita buat. Material desain dapat kita akses melalui link berikut Material Desain Angular.

Secara default angular tidak menyediakan template, tapi kita bisa menambahkannya secara manual, sekarang ketikkan perintah berikut untuk installasi material design.

ng add @angular/material
Kita bisa memilih jenis template yang kita inginkan,
![tk3](https://user-images.githubusercontent.com/62321614/80194851-35b2d800-8645-11ea-929a-af43f4152da1.PNG)
Oke, selanjutnya kita akan menerapkan template tersebut ke dalam aplikasi, ikuti langkah-langkah berikut.

Pertama kita import modul komponen material design ke dalam app.module.ts sehingga kodenya seperti ini.

import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';

import { AppRoutingModule } from './app-routing.module';
import { AppComponent } from './app.component';
import { BrowserAnimationsModule } from '@angular/platform-browser/animations';
import {MatToolbarModule} from '@angular/material/toolbar'; // tambahan baru

@NgModule({
  declarations: [
    AppComponent
  ],
  imports: [
    BrowserModule,
    AppRoutingModule,
    BrowserAnimationsModule,
    MatToolbarModule, // tambahan baru 
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }
Kemudian kita masukkan komponen material design ke dalam app.component.html, kode sebelumnya bisa kita hapus saja sehingga isinya adalah kode berikut ini saja.

<mat-toolbar color="primary">
  Aplikasi Buku Alamat
</mat-toolbar>
Kode tersebut merupakan kode html untuk membuat sebuah toolbar, bisa dilihat hasilnya dengan menjalankan projek tersebut.

selengkapnya bisa dilihat di halaman material.angular.io


![tk4](https://user-images.githubusercontent.com/62321614/80194859-3a778c00-8645-11ea-8eb5-3e0dd3a4f446.PNG)
4. Membuat desain UI
Tampilan yang akan kita buat pada aplikasi ini adalah seperti berikut ini.
![tk5](https://user-images.githubusercontent.com/62321614/80194870-3fd4d680-8645-11ea-8d29-9fa58ac94bbe.PNG)
Oke pertama kita edit dulu bagian toolbar yang sebelumnya sudah kita buat dengan menambahkan tombol tambah alamat pada bagian kanan toolbar.

Tambahkan kode css berikut ini pada app.component.css

.spacer {
	flex-grow: 1;
}
Lalu tambahkan modul komponen button pada app.module.ts

...
import {MatButtonModule} from '@angular/material/button';
...
.
.
imports: [
BrowserModule,
AppRoutingModule,
BrowserAnimationsModule,
MatToolbarModule,   
MatButtonModule,
]
Kemudian tambahkan button pada app.component.html pada bagian toolbar.

<mat-toolbar color="primary">
<span>
Aplikasi Buku Alamat
</span>
<span class="spacer"></span>
<button mat-button>Tambah Alamat</button>
</mat-toolbar>
5. Membuat card daftar alamat
Card daftar alamat digunakan untuk menampilkan data alamat. Komponen yang digunakan adalah Card, List, Icon, dan Button.

Oke, pertama import modul card, list, dan icon ke dalam app.module.ts.

...
import {MatCardModule} from '@angular/material/card';
import {MatListModule} from '@angular/material/list';
import {MatIconModule} from '@angular/material/icon';
...
.
.
imports: [
..
MatCardModule,
MatListModule,
MatIconModule,
]
Kemudian kita tambahkan kode untuk membuat desain cardnya ke dalam app.component.html, perlu di ketahui juga bahwa kita memasukkan gambar disini yang ditaruh di dalam folder src/assets, jadi kita sesuaikan juga nama gambar yang kita masukkan.

<div class="container">
<mat-card>
<mat-card-header>
  <mat-card-title>Daftar Alamat</mat-card-title>
</mat-card-header>
<mat-card-content>
  <mat-list>
    <mat-list-item>
      <img matListAvatar src="assets/avatar.png" alt="...">
      <h3 matLine> Nama Lengkap </h3>
      <p matLine>
        <span> nama@domain.com </span>           
      </p>           
    </mat-list-item>
  </mat-list>
 </mat-card-content>
</mat-card>
</div>
Lalu tambahan kode css berikut ke dalam app.component.css.

.container{
padding: 50px 100px 50px 100px;
}
Selanjutnya kita akan membuat list menu pada card tersebut.

List menu ini akan menampilkan daftar menu dalam tampilan popup yang muncul setelah sebuah tombol ditekan. Daftar menu yang akan kita tampilkan adalah DETAIL, EDIT, dan DELETE.

Untuk menampilkan menu di dalam list, kita import dulu modul matMenuModule pada app.module.ts.

...
import {MatMenuModule} from '@angular/material/menu';
..
.
.

@NgModule({
  ...
  imports: [
    ...
    MatMenuModule
  ],
  ...
})
Kemudian pada bagian app.component.html kita tambahkan kode html berikut ini di dalam mat-list yang sudah kita buat sebelumnya.

<mat-list>
        <mat-list-item>
          ...
          .
          .
          <button mat-icon-button [matMenuTriggerFor]="menu">
            <mat-icon>more_vert</mat-icon>
          </button>
          <mat-menu #menu="matMenu">
            <button mat-menu-item>Detail</button>
            <button mat-menu-item>Edit</button>
            <button mat-menu-item>Delete</button>
          </mat-menu>
        </mat-list-item>
</mat-list>
Sehingga sekarang tampilan aplikasi web kita seperti ini.
![tk4](https://user-images.githubusercontent.com/62321614/80194859-3a778c00-8645-11ea-8eb5-3e0dd3a4f446.PNG)
6. Membuat dialog penambahan alamat
Untuk menambahkan dan membuat dialog pada saat kita mengklik button tambah alamat, maka kita import dulu modul MatDialog, MatFormField, dan MatInput pada app.module.ts.

import {MatDialogModule} from '@angular/material/dialog';
import {MatFormFieldModule} from '@angular/material/form-field';
import {MatInputModule} from '@angular/material/input';
...
 @NgModule({
  ...
  imports: [
    ...
    MatDialogModule,
    MatFormFieldModule,
    MatInputModule,
    ...
  ],
 ...
 })
Selanjutnya kita buat komponen baru untuk menampilkan desain dialog, maka kita ketikkan perintah berikut ini.

ng generate component tambah-alamat
buku-alamat

Sekarang kita sudah mempunyai folder komponen tambah-alamat di bagian src/app/tambah-alamat.

Secara otomatis juga akan terbuat modul tambah-alamat pada bagian app.module.ts.

 ...
 import { TambahAlamatComponent } from './tambah-alamat/tambah-alamat.component';
 @NgModule({
  declarations: [
    AppComponent,
    TambahAlamatComponent
  ],
  ...
 })
Kemudian kita juga perlu untuk menambahkan entryComponent pada app.module.ts.

 @NgModule({
 ...
 entryComponents:[
    TambahAlamatComponent
  ]
  ...
  })
Selanjutnya kita akan buat desain untuk dialognya saat tombol tambah-alamat di klik, masuk ke bagian tambah-alamat/tambah-alamat.component.html kemudian tambahkan kode html berikut ini.

<h3 mat-dialog-title>Tambah Alamat Baru</h3>
<div mat-dialog-content>
    <mat-form-field style="width: 100%;">
        <mat-label>Nama</mat-label>
        <input matInput >
    </mat-form-field>

    <mat-form-field style="width: 100%;">
        <mat-label>Alamat</mat-label>
        <input matInput >
    </mat-form-field>

    <mat-form-field style="width: 100%;">
        <mat-label>Kota</mat-label>
        <input matInput >
    </mat-form-field>

    <mat-form-field style="width: 100%;">
        <mat-label>Propinsi</mat-label>
        <input matInput >
    </mat-form-field>

    <mat-form-field style="width: 100%;">
        <mat-label>Kode Pos</mat-label>
        <input matInput >
    </mat-form-field>

    <mat-form-field style="width: 100%;">
        <mat-label>Nomer HP</mat-label>
        <input matInput >
    </mat-form-field>

    <mat-form-field style="width: 100%;">
        <mat-label>Email</mat-label>
        <input matInput >
    </mat-form-field>
</div>
<mat-dialog-actions>
    <span class="spacer"></span>
    <button mat-button mat-dialog-close>Batal</button>    
    <button mat-raised-button color="primary" [mat-dialog-close]="true">Simpan</button>
  </mat-dialog-actions>
Lalu kita tambahkan perintah untuk menampilkan dialog, pada bagian app.component.ts tambahkan kode berikut sehingga hasilnya seperti ini.

import { Component } from '@angular/core';
//import modul dialog
import {MatDialog, MatDialogRef, MAT_DIALOG_DATA} from '@angular/material/dialog';
//import halaman dialog yang sudah dibuat pada tahap sebelumnya
import {TambahAlamatComponent} from './tambah-alamat/tambah-alamat.component';

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
  title = 'buku-alamat';
  constructor(
    public dialog:MatDialog //menambahkan variabel dialog
    ){}
    //fungsi untuk menampilkan dialog penambahan alamat baru
    buatAlamat()
    {
      const dialogRef = this.dialog.open(TambahAlamatComponent, {
        width: '450px',      
      });
      dialogRef.afterClosed().subscribe(result => {
        console.log('Dialog ditutup');     
      });
      }
}
Pertintah tersebut akan memanggil tambahAlamatComponent yang akan ditampilkan ke dalam dialog.

Kemudian kita akan menambahkan trigger pada button tambah alamat yang akan memanggil fungsi buatAlamat() yang sudah kita buat sebelumnya.

<mat-toolbar color="primary">
  <span>
    Aplikasi Buku Alamat
  </span>
  <span class="spacer"></span>
  <button mat-button (click)="buatAlamat()">Tambah Alamat</button>
</mat-toolbar>
Sehingga tampilan sampai sejauh ini adalah seperti berikut.
![tk6](https://user-images.githubusercontent.com/62321614/80194888-46634e00-8645-11ea-89f5-776b4a6b2461.PNG)
7. Membuat dialog detail alamat
Dialog detail alamat ini nantinya berfungsi untuk menampilkan detail alamat apabila tombol detail di klik pada bagian list menu. Prinsipnya sama saat kita membuat dialog tambah alamat.

Oke yang pertama kita buat dulu komponen detail alamat dengan perintah berikut.

ng g component detail-alamat
Kemudian buka file detail-alamat/detail-alamat.component.html dan tambahkan kode html berikut ini.

<h3 mat-dialog-title>Haryanto Effendi</h3>
<div mat-dialog-content>
<mat-list>
    <h3 matSubheader>Detail Alamat</h3>
    <mat-list-item>
        <mat-icon matListIcon>call</mat-icon>
        <h3 mat-line>087730300127</h3>
        <mat-divider></mat-divider>
    </mat-list-item>
    <mat-list-item>
        <mat-icon matListIcon>email</mat-icon>
        <h3 mat-line>email@domain.com</h3>
        <mat-divider></mat-divider>
    </mat-list-item>
    <mat-list-item>
        <mat-icon matListIcon>place</mat-icon>
        <h3 mat-line>Jl. Gaza no 34</h3>
        <p mat-line>Kota Yogyakarta</p>
        <p mat-line>Daerah Istimewa Yogyakarta</p>
        <mat-divider></mat-divider>
    </mat-list-item>
</mat-list>
</div>
<mat-dialog-actions>
  <span class="spacer"></span>
  <button mat-button mat-dialog-close>Tutup</button>
</mat-dialog-actions>
Lalu tambahkan detailAlamatComponent pada entryComponents yang ada pada app.module.ts.

.
.
entryComponents:[
    TambahAlamatComponent,
    DetailAlamatComponent
  ],
.
.
Kemudian import juga komponen detailAlamatComponent pada app.component.ts lalu buat fungsi untuk membuka dialog seperti berikut.

...
import {DetailAlamatComponent} from './detail-alamat/detail-alamat.component';
...
export class AppComponent {
  constructor(public dialog:MatDialog){}
  ...
  //membuka dialog detail alamat
	  detailAlamat()
	  {
	    const dialogRef = this.dialog.open(DetailAlamatComponent, {
	      width: '450px',      
	    });	
	    dialogRef.afterClosed().subscribe(result => {
	      console.log('The dialog was closed');     
	    });
	  }
}
Selanjutnya kita panggil fungsi detailAlamat() melalui tombol detail pada list menu yang ada pada app.component.html.

 ...
  <mat-menu #menu="matMenu">
            <button mat-menu-item (click)="detailAlamat()">Detail</button>
            <button mat-menu-item>Edit</button>
            <button mat-menu-item>Delete</button>
 </mat-menu>
 ...
Sehingga sekarang hasilnya seperti ini.

buku-alamat

Selanjutnya kita akan membuat Dialog konfirmasi hapus data yang berfungsi untuk memberitahu pengguna bahwa ia akan mengahpus sebuah data dan memastikan hal itu benar terjadi.

Seperti biasa kita buat dulu komponen dialog-konfirmasi dengan perintah berikut.

ng g c dialog-konfirmasi
Lalu tambahkan dialogKonfirmasiComponent pada entryComponents yang ada pada app.module.ts seperti cara sebelumnya.

Kemudian import dialogKonfirmasiComponent pada app.component.ts dan tambahkan fungsi berikut untuk menampilkan dialog.

...
 import {DialogKonfirmasiComponent} from './dialog-konfirmasi/dialog-konfirmasi.component';
 .
 .
 ...
 konfirmasiHapus()
 {
		const dialogRef = this.dialog.open(DialogKonfirmasiComponent, {
			width: '450px',      
		});
		dialogRef.afterClosed().subscribe(result => {
			if(result == true)
			{
				console.log('Menghapus data');
			}
		});
 }
 ...
Lalu tambahkan kode html berikut ini ke dalam dialog-konfirmasi/dialog-konfirmasi.html.

<div mat-dialog-content>   
<p>Apakah Anda yakin akan menghapus data?</p>
</div>
<mat-dialog-actions>
    <span class="spacer"></span>
    <button mat-button mat-dialog-close>Batal</button>    
    <button mat-raised-button color="warn" (click)="konfirmasi()">Ya, hapus!</button>
</mat-dialog-actions>
Kemudian kita tambahkan fungsi konfirmasi() pada dialog-konfirmasi.component.ts.

 ...
 import { MatDialogRef} from '@angular/material/dialog';
 .
 .
 .
 constructor(
    public dialogRef:MatDialogRef<DialogKonfirmasiComponent>
  ) { }
 konfirmasi()
  {
    	this.dialogRef.close(true);
  }
Kode tersebut berfungsi memberikan nilai true saat pengguna menekan tombol hapus.

Jangan lupa juga untuk menambahkan trigger konfirmasiHapus() pada list menu delete di app.component.html.

...
  <mat-menu #menu="matMenu">
            <button mat-menu-item (click)="detailAlamat()">Detail</button>
            <button mat-menu-item>Edit</button>
            <button mat-menu-item (click)="konfirmasiHapus()">Delete</button>
 </mat-menu>
 ...
Sekarang tampilan aplikasi web kita menjadi seperti ini.

buku-alamat
![tk7](https://user-images.githubusercontent.com/62321614/80194915-511de300-8645-11ea-8f66-d0eb47efc889.PNG)
8. Membuat API menggunakan codeigniter
Pada percobaan kali ini kita membutuhkan xampp sebagai web service.

Pertama kita lakukan installasi codeigniter, bisa di unduh di link github berikut ini https://github.com/faridsurya/restapi_codeigniter3, kemudian extract filenya ke folder htdocs pada xampp dan ubah namanya menjadi rest-api.

Selanjutnya kita akan mengatur koneksi http angular. Silahkan pasang modul http pada app.module.ts.

...
import { HttpClientModule } from '@angular/common/http';
.
.
.
@NgModule({
  declarations: [
    AppComponent,
    TambahAlamatComponent,
    DetailAlamatComponent,
    DialogKonfirmasiComponent
  ],
  imports: [
    BrowserModule,
    AppRoutingModule,
    BrowserAnimationsModule,
    HttpClientModule, //tambahan modul baru
    ...
  ],
  providers: [],
  bootstrap: [AppComponent],
  entryComponents:[
    TambahAlamatComponent,
    DetailAlamatComponent,
    DialogKonfirmasiComponent
  ]
})
export class AppModule { }
Selanjutnya adalah membuat api.service.ts dengan perintah berikut.

ng g service api
Maka akan terbuat file api.service.ts. Tambahkan kode berikut sehingga sekarang kode di api.service.ts menjadi seperti berikut.

 import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
@Injectable({
  providedIn: 'root'
})
export class ApiService {

  constructor(private http: HttpClient) { }
}
Selanjutnya adalah membuat fungsi pada api.service.ts dengan kode berikut ini.

 ...
  export class ApiService {
  constructor(private http: HttpClient) { }
  apiUrl:any='http://localhost/rest-api/index.php/api/';
  status()
  {
      return this.http.get(this.apiUrl+'status');
  }
  }
Selanjutnya kita akan memanggil data pada server melalui komponen app.component.ts dengan kode berikut.

 ...
 import {ApiService} from './api.service'; //kode tambahan
@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
  constructor(
    public dialog:MatDialog,
    public api:ApiService
    )
  {
    this.getData(); //kode tambahan
  } 
    //mengambil data pada server (kode tambahan)
	getData()
	{
		this.api.status().subscribe(res=>{
			console.log(res);
		})
	}
  .
  .
  .
 }
Kode this.getData() akan dieksekusi ketika halaman tersebut ditampilkan. Kode this.getData() akan mengeksekusi fungsi getData(). Fungsi tersebut memanggil this.api yang sudah dibuat. Service yang dipanggil pada fungsi tersebut adalah fungsi status() yang memanggil data dari server http://localhost/rest-api/index.php/api/status.

Sekarang kita jalankan dan akan tampilk status OK pada bagian network status. Jangan lupa nyalakan xampp nya.

