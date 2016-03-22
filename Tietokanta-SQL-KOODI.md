Create table dbo.Ikäraja

(avain int identity (1,1) not null,

 koodi nvarchar(1) not null,

 Ikäraja int identity (10) not null,

  constraint PK_Ikäraja_avain primary key (avain),

  constraint UQ_Ikäraja_koodi unique (koodi),

  constraint UQ_Ikäraja_Ikäraja unique (Ikäraja)

 );

 -- drop table dbo.Ikäraja;