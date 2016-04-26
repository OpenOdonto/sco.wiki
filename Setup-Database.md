Openodonto, so far, was tested and attested only for MySql Database.

So, let's install and configure.

* Install the latest version of MySql ([Download Here](http://dev.mysql.com/downloads/mysql/))

* Open your command line

* Connect to mysql client:<br/>
`mysql -u root -p`

* create the Database:<br/>
`create database openodonto`

* exit mysql client:<br/>
`exit`

* Download the DDL(Data Definition Language) sql script:<br/>
  AKA, Script for database creation, [Download HERE](https://github.com/OpenOdonto/sco/raw/master/openodonto-web/src/main/resources/DDL-v5.sql)

* Run the script <sup>[1]</sup>:<br/>
  `mysql -u root -p openodonto < DDL-v5.sql`<br/>

* Connect to mysql client again:<br/>
`mysql -u root -p`

* Create a new system user <sup>[2]</sup>:<br/>
`use openodonto;`<br/>
`insert into pessoas(nome) values ("Administrador");`<br/>
`insert into usuarios(id_pessoa,user,senha) values ("1","admin","21232f297a57a5a743894a0e4a801fc3");`<br/>

***

_1. The command must be run in the same directory where is the downloaded script file._<br/>
_2. The password is also 'admin', that is '21232f297a57a5a743894a0e4a801fc3' encoded on md5_