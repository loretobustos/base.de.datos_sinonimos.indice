# base.de.datos_sinonimos.indice
--ejercicios realizados con sinonimos e indices de corredora y corredora_respaldo
--EN CONECCION DE CORREDORA_RESPALDO
select * from corredora.empleado;
//por defecto n tienen acceso entre ellos.


grant select on corredora.empleado to corredora_respaldo;
//este se agrega en el sys y da los permisos para q acceda a las consultas. mirar nda mas
// nombre de usuario . tabla


select * from tabla_comuna;
select * from comuna; //no tiene acceso a comuna solo con el sinonimo
--11
select * from tabla_empleado;// aun asi no puede dar accesos privados solo da accesos publicos

--13
insert into tabla_comuna values (500,'Machali');
update tabla_comuna set nombre_comuna='Dalcahue' where id_comuna=500; 
delete from tabla_comuna where id_comuna=500; 


commit

//14
create or replace view vista1 as
select count(*) as "Cantidad Comunas"
from tabla_comuna; 

select * from vista1; 




--EN CONECCION CON CORREDORA
//sinonimos
select * from tabla_comuna; //aa se ve la copia de la tabla
insert into comuna values (600,'Tal-Tal'); //es solo una copia en el momento


//indices
select appaterno_emp||' '||apmaterno_emp||' '||nombre_emp
from empleado;

create index idx_empleado_nombre on 
empleado(appaterno_emp||' '||apmaterno_emp||' '||nombre_emp);


//16
//explicación del plan.
--primero el selec, explicación, luego créate, luego select y ultimo el explicac

select numrut_emp, fecnac_emp
from empleado;

create index idx_emp_rut_fecnac 
on empleado(numrut_emp, fecnac_emp);


--17 en esta se muestran dos columnas
//explicación del plan.
--primero el selec, explicación, luego créate, luego select y ultimo el explicac

select appaterno_emp||' '||apmaterno_emp||' '||nombre_emp as "Empleado",
trunc((to_date('20/08/2024')- fecnac_emp)/365)as "Edad"
from empleado;

create index idx_emp_edad 
on empleado(trunc((to_date('20/08/2024')- fecnac_emp)/365));

--18 en esta no bajoo
select nro_propiedad, direccion_propiedad, 
trunc(valor_arriendo+valor_gasto_comun) as "Total"
from propiedad;

create index idx_propiedad_suma 
on propiedad(trunc(valor_arriendo+valor_gasto_comun));


--19
select * from comuna;
--voy a crear un indice unico y voy a bloquear para que no se crree la misma columna
create unique index idx_comuna_uniq_nom ON comuna(nombre_comuna);
--no se puede creer otra comuna las condes
insert into comuna values(seq_com.NEXTVAL,'Las Condes');

--Borrar Indices
-----------------
--DROP INDEX  [esquema.]nombre_índice

--20.
drop index idx_emp_edad;
