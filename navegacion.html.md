```html
<!DOCTYPE html>
<html lang="es">
<head>
  <title>Navegación</title>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="stylesheet" href="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.3/jquery.min.js"></script>
  <script src="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/js/bootstrap.min.js"></script>
   <style type="text/css">
        html, body{
            height: 1500px;
        }
        #intro{
          background: url(purpalt.png) repeat;
          padding: 100px 15px 60px;
          color: #fff;
        }
        .texto-claro{
          color:#bfafaf;
          font-weight:12px; 
        }
        .tpad{
          padding-top:20px;
        }
   </style>


</head>
<body>
<!-- Navegacion:star -->
<div id="intro">
   <div class="container">
        <div class="row">
          <div class="col-xs-3">
            <img  class="img-responsive tpad"src="moveMe.png">
          </div>
          <div class="col-xs-9">
            <h1>Muevete <span class="texto-claro">tu compañia</span></h1>
            <p class="lead">Lorem ipsum dolor sit amet, consectetur adipiscing elit. Pellentesque suscipit gravida justo eu consequat. Curabitur in tincidunt tortor, vel congue leo. Ut lobortis ex nec libero venenatis, vel lacinia mi lacinia. In hac habitasse platea dictumst. Aenean placerat risus purus, vel tristique urna aliquet eu. Nullam porttitor arcu mauris, eget bibendum turpis venenatis ac. Suspendisse congue, tortor a pharetra gravida, purus lectus iaculis arcu, id tempus odio felis quis lectus. Vivamus posuere tortor ac venenatis accumsan. Ut fermentum eros sed turpis ullamcorper, in luctus est consequat. In hac habitasse platea dictumst.</p>
            </div>
        </div>
    </div>
  </div> 
<!-- intro star -->
<nav class="navbar navbar-inverse navbar-fixed-top" role="navigation">
    <div class="navbar-header">
        <button type="button" class="navbar-toggle" data-toggle="collapse" data-target=".navbar-collapse">
            <span class="sr-only"></span>
            <span class="icon-bar"></span>  
            <span class="icon-bar"></span>  
            <span class="icon-bar"></span>  
        </button>
        <a class="navbar-brand" href="index.html">mi logo</a>
    </div>
    <div class="navbar-collapse collapse">
        <ul class="nav navbar-nav">
            <li class="active"><a href="index.html">Inicio</a></li>
            <li><a href="blog.html">Blog</a></li>
            <li><a href="clientes.html">Clientes</a></li>
            <li><a href="contacto.html">Contacto</a></li>
            <li class="dropdown">
                <a href="#" class="dropdown-toggle" data-toggle="dropdown">Redes Sociales<b class="caret"></b></a>
                <ul class="dropdown-menu">
                    <li><a href="facebook.html">Facebook</a></li>   
                    <li><a href="google.html">Google +</a></li> 
                    <li><a href="twitter.html">Twitter</a></li> 
                </ul>
                 <li class="dropdown">
                <a href="#" class="dropdown-toggle" data-toggle="dropdown">Bancos<b class="caret"></b></a>
                <ul class="dropdown-menu">
                    <li><a href="santander.html">Santander</a></li>   
                    <li><a href="bankia.html">Bankia</a></li> 
                    <li><a href="cajamar.html">Cajamar</a></li> 
                </ul>
            </li>
        </ul>
    </div>
</nav>
<!-- navegacion end -->
```