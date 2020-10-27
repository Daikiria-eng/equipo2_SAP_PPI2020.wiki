# Diagramas
## Entidad relación

![jaslkdf](https://raw.githubusercontent.com/Daikiria-eng/equipo2_SAP_PPI2020/master/documentacion/ppi_square.PNG)
## Relacional

![alskdjfklajsdf](https://raw.githubusercontent.com/Daikiria-eng/equipo2_SAP_PPI2020/master/documentacion/RANK_MR.PNG)

<table>
	<tr>
		<td><h4>Nombre</h4></td>
		<td>Registrar</td>
	</tr>
	<tr>
		<td><h4>Objetivo:</h4><h4></td>
		<td>Identificar a los usuarios, para que
			puedan disponer de los servicios.</td>
	</tr>
	<tr>
		<td><h4>Metodo</td>
		<td><h4>URL</td></td>
		<td><h4>Parametros</h4></td>
		<td><h4>Datos</h4></td>
	</tr>
	<tr>
		<td>POST</td>
		<td>/Registrarse</td>
		<td>
			{
				"Nombre": String,
				"Correo": String,
				"Barrio": String,
				"Direccion": String
			}
		</td>
		<td>
			{
				"vacio": vacio
			}
		</td>
	</tr>
</table>
-Abarrotero: direccion nombre
-productos: actualizacion de los productos