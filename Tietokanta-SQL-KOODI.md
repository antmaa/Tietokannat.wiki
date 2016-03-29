Create table dbo.Ikäraja

(avain int identity (1,1) not null,

 koodi nvarchar(1) not null,

 Ikäraja int identity (10) not null,

  constraint PK_Ikäraja_avain primary key (avain),

  constraint UQ_Ikäraja_koodi unique (koodi),

  constraint UQ_Ikäraja_Ikäraja unique (Ikäraja)

 );

 -- drop table dbo.Ikäraja;

************

Create table dbo.Elokuva

(avain int identity (1,1) not null,

Tunniste nvarchar(20) not null,

Nimi nvarchar(50) not null,

Valmistusaika date not null,

genre_avain int not null,

henkilo_avain int not null,

constraint PK_elokuva_avain primary key (avain),

constraint UQ_elokuva_tunniste unique (tunniste),

constraint UQ_elokuva_nimi unique (nimi)

constraint FK_elokuva_genre_avain

foreign key (genre_avain) references genre(avain),

constraint FK_elokuva_henkilo_avain

foreign key (henkilo_avain) references henkilo(avain)

);

-- drop table dbo.Elokuva

*********

Create table dbo.Studio

 (avain int identity (1,1) not null,

 koodi nvarchar(1) not null,

 Nimi nvarchar (10) not null,

 Elokuva_avain int not null,

  constraint PK_Studio_avain primary key (avain),

  constraint UQ_Studio_koodi unique (koodi),

  constraint UQ_Studio_Ikäraja unique (Ikäraja),

  constraint FK_elokuva_elokuva_avain

  foreign key (elokuva_avain) references elokuva(avain)

 );

 --drop table dbo.Studio

******

Create table dbo.henkilo

(avain int identity (1,1) not null,

Nimi nvarchar(50) not null,

Sukunimi nvarchar(50) not null,

syntymaaika date not null,

constraint PK_henkilo_avain primary key (avain),

constraint UQ_henkilo_syntymaaika unique (syntymaaika)
);

--drop table dbo.henkilo

*****

Create table dbo.toimenkuva

(avain int identity (1,1) not null,

koodi nvarchar(1) not null,

nimike nvarchar(20) not null,

selite nvarchar(255) null,

constraint PK_toimenkuva_avain primary key (avain),

constraint UQ_toimenkuva_koodi unique (koodi),

constraint UQ_toimenkuva_nimike unique (nimike)
);

--drop table dbo.toimenkuva