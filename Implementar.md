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

			{<br>			
				"Nombre": String,<br>
				"Correo": String,<br>
				"Barrio": String,<br>
				"Direccion": String<br>
			}
			}
		</td>
		<td>

			{<br>
                               "code_user": String<br>
		</td>
	</tr>
</table>
<table>
	<tr>
		<th>Nombre</th>
		<td>Actualizar información</td>
	</tr>
	<tr>
		<th>Objetivo</th>
		<td>Identificar los cambios en los usuarios, para hacer una correcta prestación del servicio</td>
	</tr>
	<tr>
		<th>Metodo</th>
		<th>URL</th>
		<th>Parametros</th>
		<th>Datos</th>
	</tr>
	<tr>
		<td>PUT</td>
		<td>/Usuario</td>
		<td>
			{<br>
				"code_user": String
			}
		</td>
		<td>
			{<br>
				"dirección": string,
				"nombre": string,
				"barrio": string,
				"ciudad": string
			}
		</td>
	</tr>
</table>
<table>
	<tr>
		<th>Nombre</th>
		<td>Búsqueda</td>
	<tr>
	<tr>
		<th>Objetivo</th>
		<td>Proporcionarle a los usuarios las opciones de su necesidad</td>
	</tr>
	<tr>
		<th>Método</th>
		<th>URL</th>
		<th>Parámetros</th>
		<th>Datos</th>
	</tr>
	<tr>
		<td>GET</td>
		<td>/Buscar</td>
		<td>
			{<br>
				"busqueda": string<br>
			}
		</td>
		<td>
			{<br>
				"nombre": String,</br>
				"lugar": String,</br>
				"direccion": String,</br>
				"domiciliciario" String,</br>
				"abarrote": String,</br>
				"ciudad": String</br>
			}<br>
		</td>
	</tr>
</table>

<table>
	<tr>
		<th>Nombre</th>
		<td>Carritos</td>
	<tr>
	<tr>
		<th>Objetivo</th>
		<td>Crear una lista de productos a comprar</td>
	</tr>
	<tr>
		<th>Método</th>
		<th>URL</th>
		<th>Parámetros</th>
		<th>Datos</th>
	</tr>
	<tr>
		<td>POST</td>
		<td>/Productos</td>
		<td>
			{<br>
				"Código_carrito": string<br>
			}
		</td>
		<td>
			{<br>
				"productos": String,<br>
			        "Código_de_Cupon_de_descuento": Int,<br>
				"abarrote": String
				
			}
</table>
<table>
	<tr>
		<th>Nombre</th>
		<td>Carritos</td>
	<tr>
	<tr>
		<th>Objetivo</th>
		<td>Actualizar lista de productos a comprar</td>
	</tr>
	<tr>
		<th>Método</th>
		<th>URL</th>
		<th>Parámetros</th>
		<th>Datos</th>
	</tr>
	<tr>
		<td>PUT</td>
		<td>/Productos</td>
		<td>
			{<br>                                
				"productos": String,<br>
			        "Código_de_Cupon_de_descuento": Int,<br>
				"abarrote": String
			}
		</td>
		<td>
			{<br>
   	             "Código_carrito":string<br>				
			}
</table>