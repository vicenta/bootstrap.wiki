<!DOCTYPE html>
<html lang="es">
<head>
  <title>Navegación</title>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link href='https://fonts.googleapis.com/css?family=Lato:400,300' rel='stylesheet' type='text/css'>
   <link rel="stylesheet" href="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/css/bootstrap.min.css">
  <link href='https://fonts.googleapis.com/css?family=Abel' rel='stylesheet' type='text/css'>
  <link rel="stylesheet" href="./assets/styles/bootstrap.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.3/jquery.min.js"></script>
  <script src="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/js/bootstrap.min.js"></script>
  
<link rel="stylesheet" href="./assets/styles/estilo.css">


</head>
<body>
<!-- Navegacion:star -->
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
<!-- esto es el codigo para crear un caruosel -->
<div id="myCarousel" class="carousel slide">
  <ol class="carousel-indicators">
    <li data-target="#myCarousel" data-slide-to="0" class="active"></li>
    <li data-target="#myCarousel" data-slide-to="1"></li>
    <li data-target="#myCarousel" data-slide-to="2" ></li>
   <!--  esto son los puntos redondos del caruosel que me lleva alas imagenes que seleccione
    -->

  </ol>
    <div class="carousel-inner">
      <div class="item active">
        <img src="./assets/img/slide1.jpg" alt="">
        <div class="container active">
          <div class="carousel-caption">
            <h1>MUEVEME</h1>
            <p>loren ipsum esto no me funciona tendre que volver a probar a arrancarlo </p>
            <p><a href="" class="btn btn-primary btn-large">entra hoy</a></p>
          </div>
        </div>
      </div>
      <div class="item">
        <img src="./assets/img/slide2.jpg" alt="">
        <div class="container active">
          <div class="carousel-caption">
            <h1>MUEVEME</h1>
            <p>loren ipsum esto no me funciona tendre que volver a probar a arrancarlo </p>
            <p><a href="" class="btn btn-primary btn-large">entra hoy</a></p>
          </div>
        </div>
      </div>
      <div class="item">
        <img src="./assets/img/slide3.jpg" alt="">
        <div class="container active">
          <div class="carousel-caption">
            <h1>MUEVEME</h1>
            <p>loren ipsum esto no me funciona tendre que volver a probar a arrancarlo </p>
            <p><a href="" class="btn btn-primary btn-large">entra hoy</a></p>
          </div>
        </div>
      </div>
    </div>

    <a class="left carousel-control" href="#myCarousel" data-slide="prev" ><span class="glyphicon glyphicon-chevron-left"></span></a>
    <a class="right carousel-control" href="#myCarousel" data-slide="next" ><span class="glyphicon glyphicon-chevron-right"></span></a>
<!-- esto es para que se pasen las imagenes y salgan las dos flechas -->
  </div>


<!-- intro star -->
<div id="intro">
   <div class="container">
        <div class="row">
          <div class="col-xs-3">
            <img  class="img-responsive tpad"src="./assets/img/moveMe.png">
          </div>
          <div class="col-xs-9">
            <h1>Muevete <span class="texto-claro">tu compañia</span></h1>
            <p class="lead">Lorem ipsum dolor sit amet, consectetur adipiscing elit. Pellentesque suscipit gravida justo eu consequat. Curabitur in tincidunt tortor, vel congue leo. Ut lobortis ex nec libero venenatis, vel lacinia mi lacinia. In hac habitasse platea dictumst. Aenean placerat risus purus, vel tristique urna aliquet eu. Nullam porttitor arcu mauris, eget bibendum turpis venenatis ac. Suspendisse congue, tortor a pharetra gravida, purus lectus iaculis arcu, id tempus odio felis quis lectus. Vivamus posuere tortor ac venenatis accumsan. Ut fermentum eros sed turpis ullamcorper, in luctus est consequat. In hac habitasse platea dictumst.</p>
            </div>
        </div>
  </div>
</div>
<!-- intro end -->
<!-- los hr sirven para crear lineas -->
<!-- Contenido:stard -->
<div class="container padded">
  <div class="row">
    <div class="col-lg-12"><h2>CUATRO MONOS</h2><hr></div>
  </div>
  <div class="row">
    <div class="col-sm-6 col-md-3">
      <img src="./assets/img/speed.jpg" alt="" class="img-circle img-responsive">
      <h3>Velocidad</h3>
      <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Excepturi impedit, obcaecati provident, explicabo modi architecto debitis soluta. Quaerat, dolores necessitatibus tempore odio ratione rerum, ipsa commodi dolor aliquam perspiciatis ex.saliendoexplicabo modi architecto debitis soluta. Quaerat, dolores necessitatibus tempore odio ratione rerum, ipsa commodi
      <a href="#" class="btn btn-default">ver detalles &raquo;</a></p>
    </div>
    <div class="col-sm-6 col-md-3">
      <img src="./assets/img/eco.jpg" alt="" class="img-circle img-responsive">
      <h3>Velocidad</h3>
      <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Excepturi impedit, obcaecati provident, explicabo modi architecto debitis soluta. Quaerat, dolores necessitatibus tempore odio ratione rerum, ipsa commodi dolor aliquam perspiciatis ex.saliendo
      <a href="#" class="btn btn-default">ver detalles &raquo;</a></p>
    </div>
   <!--  aqui ponemos clearfix para que podamos ver las imagenes sin que se muevan -->
    <div class="clearfix hidden-md hidden-lg"></div>
    <div class="col-sm-6 col-md-3">
      <img src="./assets/img/scenic.jpg" alt="" class="img-circle img-responsive">
      <h3>Velocidad</h3>
      <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Excepturi impedit, obcaecati provident, explicabo modi architecto debitis soluta. Quaerat, dolores necessitatibus tempore odio ratione rerum, ipsa commodi dolor aliquam perspiciatis ex.saliendo
      <a href="#" class="btn btn-default">ver detalles &raquo;</a></p>
    </div>
    <div class="col-sm-6 col-md-3">
      <img src="./assets/img/safety.jpg" alt="" class="img-circle img-responsive">
      <h3>Velocidad</h3>
      <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Excepturi impedit, obcaecati provident, explicabo modi architecto debitis soluta. Quaerat, dolores necessitatibus tempore odio ratione rerum, ipsa commodi dolor aliquam perspiciatis ex.saliendo
      <a href="#" class="btn btn-default">ver detalles &raquo;</a></p>
    </div>
  </div>
</div>
<!-- esto son las imagenes circulares -->
<!-- Contenido_end -->

   
<!-- Marquetink:stard -->
<div class="marketing">
    <div class="container">
      <div class="row">
        <div class="col-sm-6">
        <img class="img-responsive tpad" src="assets/img/app.png">
          
        </div>
        <div class="col-sm-6">
          <h3>SIEMPRE A MANO</h3><hr>

          <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Voluptatem aliquid possimus officiis esse qui vel rerum, non dicta eligendi quaerat quos blanditiis, quo ab aut, tenetur dolor ex tempora eveniet.</p>
          <a href="#" class="btn btn-large btn-primary">quedatelo</a>
        </div>
      </div>
    </div>
</div>
<!-- Marqueting-end -->
<!-- panel info:start -->
<div class="info">
    <div class="container">
        <div class="row">
          <div class="col-sm-6 tabbable">
              <ul class="nav nav-tabs">
                <li class="active"><a href="#android" data-toggle="tab">Android</a>
                </li>
                <li><a href="#bb" data-toggle="tab">Blacberry</a></li>
                <li><a href="#ios" data-toggle="tab">ios</a></li>
                <li><a href="#win" data-toggle="tab">Windows</a></li>
              </ul>
              <div class="tab-content">
                <div class="tab-pane fade in active" id="android">

                  <p>Android <span class="glyphicon glyphicon-star" aria-hidden="true"></span></p>
                </div>

                <div class="tab-pane fade in " id="bb">
                  <p>Blackberry <span class="glyphicon glyphicon-star" aria-hidden="true"></span><img src="http://www.brandsoftheworld.com/sites/default/files/styles/logo-thumbnail/public/072011/blackberry.png?itok=32vgvw6z" width="200" class="pull-right" alt=""></p>
                </div>

                <div class="tab-pane fade in " id="ios">
                  <p>ios <span class="glyphicon glyphicon-star" aria-hidden="true"></span></p>
                </div>

                <div class="tab-pane fade in " id="win">
                  <p>Windows <span class="glyphicon glyphicon-star" aria-hidden="true"></span><img src="http://4.bp.blogspot.com/-agIfOtKyeR4/Txs8qOJAlhI/AAAAAAAABag/ETIWUMkxLNc/s1600/WindowsLogo_256x256.png" width="200" class="pull-right" alt=""></p>
                </div>

              </div>
                
          </div>
          <div class="col-sm-4 col-sm-offset-2">
          <blockquote>
            <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Voluptates fugiat at ex temporibus, assumenda facilis iure mollitia expedita aperiam deserunt inventore quos, nobis quibusdam recusandae officia, nam ea optio sapiente?</p>
          <small>Papa noel,<cite>me gusta</cite></small>
          </blockquote>
            <!-- notas aqui -->
          </div>
        </div>
    </div>
  </div>

<!-- panel info end -->
<div class="ftr">
  <div class="container">
      <div class="row">
        <footer>
          <div class="pull-left ft-space">
            <address>
              <h3>Tame</h3>
              Gregorio Gea 61 <br>
              Mislata <br>
              <a href="mailto: tameformacion.com "><span class="glyphicon glyphicon-envelope"aria-hidden="true" ></span>
                                                   tameformacion.com</a><br>
              <a href="tel: 96 3597244 "><span class="glyphicon glyphicon-earphone" aria-hidden="true"></span>963597244</a><br>
            </address>
          </div>
          <div class="pull-right">
            <img src="assets/img/moveMe.png" alt="./assets/img/skyline.png" class="responsive">
            <p>&copy;<b>Mi Copyright</b> 2015 casi 16</p>
         </div>
        </footer>
      </div>
    </div>
</div>
<script >
  $(function(){
    $('.carousel').carousel({
      interval:4000
    })
  })
</script>

</body>
</html>