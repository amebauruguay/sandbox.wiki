# JS search on DOM

`<input type=”text” class=”search”>`
`<input type=”text” class=”submit”>`
`<ul>`
	`<li>item 1</li>`
`<li>item 2</li>`
`<li>item 3</li>`
`<li>item 4</li>`
`</ul>`

Queremos que el listado de items se filtre si el usuario introduce algo en el search.

Establecemos un ‘listener’ en el campo de busqueda.

$(‘.search’).keyup(filtrar);



Definimos que elementos vamos a filtrar

function filtrar() {
	$(‘.itemsToSearch li’).each(hideOrShow);
}


Mostramos / ocultamos el elemento


function hideOrShow(){
var seachfor = $(‘.search’).val();
var seachIn = $(this).text();
if(searchIn.indexOf(searchFor) >= 0) {
$(this).show();
} else {
	$(this).hide();
}
}


