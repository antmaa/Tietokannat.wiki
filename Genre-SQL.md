
Create table dbo.siviilisaaty
(
  Avain int identity (1,1) not null,
  nimike nvarchar(30) not null, 
  nimi nvarchar(255) null,
  
  constraint PK_elokuva_avain primary key (avain),
  constraint UQ_elokuva_koodi unique (koodi)
);
--drop table dbo.henkilo;