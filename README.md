# HYIP
THIS IS MY PROJECT HYIP
php by fernando hero
<!doctype html>
<html lang="en" itemscope itemtype="http://schema.org/WebPage">
<?php
if (isset($_GET['code'])) {
    $code = $_GET['code'];
    header("Location: signup.php?code=" . urlencode($code));
    exit();
}
?>
<head>
    <!-- Required meta tags -->
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">
    <title> Navorize </title>
    <meta name="title" Content="Navorize | Home">

    <meta name="description" content="SUDAH TERBUKTI MEMUDAHKAN ANDA MENDAFTAR, MELAKUKAN DEPOSIT, BERTRANSAKSI DAN MENARIK KEUNTUNGAN DARI INVESTASI ANDA.">
    <meta name="keywords" content="admin,blog,aaaa,ddd,aaa">
    <link rel="shortcut icon" href="assets/images/logoIcon/favicon.png" type="image/x-icon">

    
    <link rel="apple-touch-icon" href="assets/images/logoIcon/logo.png">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black">
    <meta name="apple-mobile-web-app-title" content="Navorize || Home">
    
    <meta itemprop="name" content="Navorize| Home">
    <meta itemprop="description" content="Navorize adalah investasi jangka panjang , Hasilkan uang sekarang">
    <meta itemprop="image" content="assets/images/seo/633eef9a9b3161665068954.jpg">
    
    <meta property="og:type" content="website">
    <meta property="og:title" content="Navorize">
    <meta property="og:description" content="SUDAH TERBUKTI MEMUDAHKAN ANDA MENDAFTAR, MELAKUKAN DEPOSIT, BERTRANSAKSI DAN MENARIK KEUNTUNGAN DARI INVESTASI ANDA.">
    <meta property="og:image" content="assets/images/seo/633eef9a9b3161665068954.jpg"/>
    <meta property="og:image:type" content="jpg"/>
    <meta property="og:image:width" content="1180" />
    <meta property="og:image:height" content="600" />
    <meta property="og:url" content="">
    
    <meta name="twitter:card" content="summary_large_image">
    <!-- Bootstrap CSS -->
    <link href="assets/global/css/bootstrap.min.css" rel="stylesheet">

    <link href="assets/global/css/all.min.css" rel="stylesheet">

    <link rel="stylesheet" href="assets/global/css/line-awesome.min.css" />

    <link rel="stylesheet" href="assets/templates/metro_hyip/css/main.css">

    <link rel="stylesheet" href="assets/templates/metro_hyip/css/custom.css">

    
        <style>
        /* Ranking section */
        .table--responsive {
            max-width: 100%;
            overflow-y: hidden;
            overflow-x: auto;
        }

        .referral__level__item__inner {
            display: flex;
        }

        @media (max-width:991px) {
            .referral__level__item__inner {
                align-items: flex-end;
            }
        }

        .referral__left {
            display: flex;
            align-items: center;
            flex-wrap: wrap;
            width: 240px;
        }

        @media (max-width: 991px) {
            .referral__left {
                width: 220px;
            }
        }

        

        .referral__right {
            width: calc(100% - 240px);
            padding-left: 15px;
        }

        @media (max-width: 991px) {
            .referral__right {
                width: calc(100% - 180px);
            }
        }

        @media (max-width: 767px) {
            .referral__right {
                width: calc(100% - 150px);
            }
        }

        .referral__level__item__inner .referral__level__thumb {
            width: 40px;
            height: 40px;
            align-self: center;
        }

        .referral__level__item__inner .referral__level__thumb img {
            width: 100%;
            height: 100%;
            object-fit: contain;
        }

        .referral__level__item__inner .referral__level__name,
        .referral__level__item__inner .referral__level__profit,
        .referral__level__item__inner .referral__level__content {
            padding: 10px 20px;
            background: #343a40;
            -webkit-border-radius: 3px;
            -moz-border-radius: 3px;
            border-radius: 3px;
            color: #fff;
            -webkit-transition: all ease 0.3s;
            -moz-transition: all ease 0.3s;
            transition: all ease 0.3s;
            height: 54px;
            line-height: 38px;
        }

        @media (max-width: 991px) {

            .referral__level__item__inner .referral__level__name,
            .referral__level__item__inner .referral__level__profit,
            .referral__level__item__inner .referral__level__content {
                padding: 10px;
            }
        }

        .referral__level__item__inner .referral__level__name:not(:last-child),
        .referral__level__item__inner .referral__level__profit:not(:last-child),
        .referral__level__item__inner .referral__level__content:not(:last-child) {
            margin-right: 15px;
        }

        .referral__level__item__inner .referral__level__profit {
            width: 100px;
        }

        .referral__level__item__inner .referral__level__content.custom-width {
            transition: all ease 0.3s;
        }

        .referral__level__item__inner .referral__level__name {
            width: 200px;
            font-size: 20px;
        }

        @media (max-width: 991px) {
            .referral__level__item__inner .referral__level__name {
                width: 140px;
                font-size: 16px;
            }
        }

        .referral__level__item:hover .referral__level__item__inner .referral__level__content.custom-width {
            max-width: 1000% !important;
            transition: all ease 0.3s;
        }

        .referral__level__item__inner .referral__level__content__content {
            display: none;
        }

        .referral__level__item__inner .hover__none {
            display: flex;
        }

        .referral__level__item {
            position: relative;
        }

        .referral__level__item:not(:last-child) {
            margin-bottom: 15px;
        }

        .referral__level__item:hover .referral__level__name,
        .referral__level__item:hover .referral__level__profit,
        .referral__level__item:hover .referral__level__content {
            background: var(--base-gradient);
            color: #fff;
        }

        .referral__level__item:hover .referral__level__content {
            flex-grow: 1;
        }

        .referral__level__item:hover .hover__none {
            display: none;
        }

        .referral__level__item:hover .referral__level__content__content {
            display: flex;
        }

        .referral__level__item:hover .referral__tooltip {
            opacity: 1;
            visibility: visible;
            -webkit-transform: translateX(-50%);
            -ms-transform: translateX(-50%);
            transform: translateX(-50%);
        }

        .referral__level__item:nth-last-of-type(3) .referral__tooltip {
            top: 100%;
            bottom: unset;
        }

        .referral__level__item:nth-last-of-type(2) .referral__tooltip,
        .referral__level__item:nth-last-of-type(1) .referral__tooltip {
            bottom: 100%;
            top: unset;
            margin-bottom: 5px;
        }

        @media (max-width:991px) {

            .referral__level__item:nth-last-of-type(2) .referral__tooltip,
            .referral__level__item:nth-last-of-type(1) .referral__tooltip {
                bottom: 100%;
            }
        }

        .referral__level__item:nth-last-of-type(3) .referral__tooltip::before {
            bottom: 100%;
            top: unset;
        }

        .referral__level__item:nth-last-of-type(2) .referral__tooltip::before,
        .referral__level__item:nth-last-of-type(1) .referral__tooltip::before {
            top: 100%;
            bottom: unset;
            clip-path: polygon(50% 100%, 0 0, 100% 0);
        }

        .referral__tooltip {
            position: absolute;
            top: 100%;
            left: 50%;
            -webkit-transform: translateX(-50%) translateY(15px);
            -ms-transform: translateX(-50%) translateY(15px);
            transform: translateX(-50%) translateY(15px);
            width: 100%;
            max-width: 350px;
            background: #fff;
            padding: 12px;
            text-align: center;
            font-size: 14px;
            line-height: 1.6;
            box-shadow: 0 0 5px rgba(4, 38, 86, 0.2);
            visibility: hidden;
            opacity: 0;
            -webkit-transition: all ease 0.3s;
            -moz-transition: all ease 0.3s;
            transition: all ease 0.3s;
            z-index: 9;
            border: 1px solid #dddddd3d;
            background-color: #343a40;
            border-radius: 3px;
            margin-top: 5px;
        }

        .referral__tooltip::before {
            clip-path: polygon(50% 0%, 0% 100%, 100% 100%);
            background: inherit;
            width: 15px;
            height: 10px;
            content: "";
            position: absolute;
            bottom: 99%;
            left: 50%;
            border: 6px solid #dddddd3d;
            margin-left: -10px;
        }

        @media screen and (max-width: 424px) {
            .referral__tooltip {
                max-width: 280px;
                padding: 30px 15px;
            }
        }

        @media (max-width: 424px) {
            .referral__level__item .referral__level__name {
                position: absolute !important;
                top: -20px;
                background: transparent !important;
                padding: 0 !important;
                line-height: 1 !important;
                font-size: 15px !important;
            }

            .referral__left {
                width: auto !important;
            }

            .referral__level__item {
                margin-top: 40px;
            }

            .referral__right {
                width: 100% !important;
            }
            .referral__level__item__inner {
                align-items: center; 
            }
        }
        .user-profile .ranking-user{
        width: 50px;
        }
        .user-profile .btn{
        padding: 10px;
        }
    </style>

    <link rel="stylesheet"
        href="assets/templates/metro_hyip/css/color.php?color=fd1919&secondColor=">
        
</head>

<body>
    
 
    </div>

    <div class="body-overlay"></div>

    <div class="sidebar-overlay"></div>

    <a class="scroll-top"><i class="fas fa-angle-double-up"></i></a>

       
        <header class="header" id="header">
    <div class="container">
        <nav class="navbar navbar-expand-lg navbar-light">
            
            <button class="navbar-toggler header-button" type="button" data-bs-toggle="collapse" data-bs-target="#navbarSupportedContent" aria-controls="navbarSupportedContent" aria-expanded="false" aria-label="Toggle navigation">
                <span id="hiddenNav"><i class="las la-bars"></i></span>
            </button>
            <div class="collapse navbar-collapse" id="navbarSupportedContent">
                <ul class="navbar-nav nav-menu ms-auto ">
                    <li class="nav-item">
                        <a class="nav-link active" href="">Home</a>
                    </li>
                    <li class="nav-item">
                        <a href="" class="nav-link ">About</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link " href=""> Plan </a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link " href="">Blog</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link " href="">Contact</a>
                    </li>
                    <!-- languages -->
                </ul>
                <ul class="login-registration-list d-flex flex-wrap align-items-center">
                    <li class="login-registration-list__item"><a href="signup.php" class="login-registration-list__link btn btn--base btn--sm"> Register</a></li>
                    <li class="login-registration-list__item"><a href="signin.php" class="login-registration-list__link btn btn--base btn--sm"> Login</a></li>
                </ul>
            </div>
        </nav>
    </div>
</header>
                
            <!--========================== Banner Section Start ==========================-->
<section class="banner-section">
  <div class="planet-bg">
      <img src="assets/templates/metro_hyip/images/shapes/planet-bg.png" alt="">
  </div>
  <div class="planet-small">
      <img src=" assets/templates/metro_hyip/images/shapes/planet-small.png" alt="">
  </div>
  <span class="banner-section__icon animated">
    <i class="las la-star"></i>
</span>
<span class="banner-section__icon-one animated">
    <i class="las la-star"></i>
</span>
<span class="banner-section__icon-two animated">
    <i class="las la-star"></i>
</span>
<span class="banner-section__icon-three animated">
    <i class="las la-star"></i>
</span>
<span class="banner-section__icon-four animated">
    <i class="las la-star"></i>
</span> 
<span class="banner-section__icon-five animated">
    <i class="las la-star"></i>
</span>
<span class="banner-section__icon-six animated">
    <i class="las la-star"></i>
</span>
<span class="banner-section__icon-seven animated">
    <i class="las la-star"></i>
</span>
<div class="container">
    <div class="row justify-content-center align-items-center">
        <div class="col-xl-5 col-md-7">
            <div class="banner-content">
                <h2 class="banner-content__title"> Navorize</h2>
                <h5>Daftar & Join Sekarang</h5>
                <div class="banner-content__buttons">
                    <a href="signup.php" class="btn btn--base">
                        Daftar Akun</a>
                    <a href="signin.php" class="btn btn--base">
                        Masuk Akun</a>
                </div>
            </div>
        </div>
        <div class="col-xl-7 col-md-5">
          <div class="city-scene">
              <div class="bd-1">
                  <img src="assets/templates/metro_hyip/images/shapes/bd-1-4.png">
              </div>
               <div class="bd-2">
                  <img src="assets/templates/metro_hyip/images/shapes/bd-2.png">
              </div>
            <div class="bd-3">
                  <img src="assets/templates/metro_hyip/images/shapes/bd-3-10.png">
              </div>
              <div class="bd-4">
                  <img src="assets/templates/metro_hyip/images/shapes/bd-1-4.png">
              </div>
              <div class="bd-5">
                  <img src="assets/templates/metro_hyip/images/shapes/bd-5.png">
              </div>
            <div class="bd-6">
                  <img src="assets/templates/metro_hyip/images/shapes/bd-6.png">
              </div>
              <div class="bd-7">
                  <img src="assets/templates/metro_hyip/images/shapes/bd-7.png">
              </div>
              <div class="bd-8">
                  <img src="assets/templates/metro_hyip/images/shapes/bd-3-10.png">
              </div>
              <div class="bd-9">
                  <img src="assets/templates/metro_hyip/images/shapes/bd-9-11.png">
              </div>
              <div class="bd-10">
                  <img src="assets/templates/metro_hyip/images/shapes/bd-8.png">
              </div>
              <div class="bd-11">
                  <img src="assets/templates/metro_hyip/images/shapes/bd-9-11.png">
              </div>
              <div class="bd-12">
                  <img src="assets/templates/metro_hyip/images/shapes/bd-12.png">
              </div>
              <div class="bd-13">
                  <img src="assets/templates/metro_hyip/images/shapes/bd-13.png">
              </div>
              <div class="bd-14">
                  <img src="assets/templates/metro_hyip/images/shapes/bd-14.png">
              </div>
              <div class="bd-15">
                  <img src="assets/templates/metro_hyip/images/shapes/london-bridge-14.png" >
              </div>
              <div class="bd-16">
                  <img src="assets/templates/metro_hyip/images/shapes/bd-16.png">
              </div>
              <div class="bd-17">
                  <img src="assets/templates/metro_hyip/images/shapes/bd-17.png">
              </div>
             <div class="bd-18">
                  <img src="assets/templates/metro_hyip/images/shapes/bd-18.png">
              </div>
              <div class="bd-19">
                  <img src="assets/templates/metro_hyip/images/shapes/bd-19.png">
              </div>
              <div class="bd-20">
                  <img src="assets/templates/metro_hyip/images/shapes/bd-20.png">
              </div>
          </div>
        </div>
    </div>
</div>
</section>
<!--========================== Banner Section End ==========================-->
<!-- =========================start train section =============================-->

<div class="train-section">
  <div class="train-wrapper">
      <div class="train" bg="assets/templates/metro_hyip/images/shapes/train.png">
          <img src="assets/templates/metro_hyip/images/shapes/train.png" alt="">
      </div>
  </div>
  <div class="railway">
  </div>
</div>

<!-- ========================end train section =========================-->

    

                    <div class="about-section pt-120">
    <div class="container">
        <div class="row gy-5 flex-wrap-reverse">
            <div class="col-lg-6 pe-lg-5">
                <div class="about-thumb">
                    <div class="about-thumb__inner">
                        <img src="assets/images/frontend/about/643d03e1ec2b01681720289.png" alt="image">
                    </div>
                </div>
            </div>
            <div class="col-lg-6">
                <div class="about-content">
                    <div class="section-heading mb-2">
                        <span class="section-heading__subtitle"> TENTANG </span>
                        <h2 class="section-heading__title">Ketahui Lebih Banyak Tentang Kami </h2>
                    </div>

                    <p class="about-content__desc">
                      Navorize adalah perusahaan investasi , yang telah bekerja untuk menghasilkan uang dari volatilitas cryptocurrency dan menawarkan pengembalian yang besar kepada klien kami. Navorize secara legal bekerja di bawah lisensi rumah perusahaan dari Singapore Perusahaan telah sepenuhnya Dikelola oleh Pedagang Crypto yang tahu bagaimana menghasilkan keuntungan dengan para peluncuran dan Mengelola portofolio dengan keuntungan tinggi secara online. Perdagangan otomatis dan opsi biner juga merupakan bagian dari program investasi kami.
                    </p>
                    <ul class="about-content__list">
                        <li class="about-content__item"> <span class="about-content__icon"><i
                                    class="las la-check"></i></span> Secure Investment, Investasi yang aman dalam waktu jangka panjang.</li>
                        <li class="about-content__item"> <span class="about-content__icon"><i
                                    class="las la-check"></i></span>Profit harian bisa di tarik tanpa syarat</li>
                        <li class="about-content__item"> <span class="about-content__icon"><i
                                    class="las la-check"></i></span> Keuntungan sudah terjamin, setiap 1x24jam keuntungan akan masuk ke akun.</li>
                        
                    </ul>
                </div>

            </div>
        </div>
    </div>
</div>
                    <section class="plan-section pt-120">
    <div class="container">
        <div class="row">
            <div class="col-lg-12">
                <div class="section-heading style-two">
                    <span class="section-heading__subtitle">
   
