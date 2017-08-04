1,2,3
1,2

inner join -> comunes en ambas colecciones
left outer join -> 
1 - null
2 - 2
3 - 3

NUNCA -> SELECT * FROM (Asterisco)

EJemplo de consulta 
var sql = select * from table where (id=@id or @id is null);
Comando : exec sp_exdecutesql 'sql', @id int, @id=1