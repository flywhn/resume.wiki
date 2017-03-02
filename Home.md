<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <meta name="apple-mobile-web-app-capable" content="yes" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no" />
    <title>Yufan</title>
    <meta name="description" content="小雨的失乐园" />
    <meta name="keywords" content="yufan,syhily,web,javascript,html,css,jquery,java,development" />
    <link rel="icon" type="image/ico" href="favicon.ico" />
    <link rel="stylesheet" type="text/css" media="all" href="css/perfect-scrollbar.css" />
    <link rel="stylesheet" type="text/css" media="all" href="style.css" />
</head>
<body>

<!-- Simple splash screen-->
<div id="splash">
    <div class="color-line"></div>
    <div class="splash-title"><h1>Yufan</h1>
        <p>Now Loading ... 少女が祈ってる ...</p><img src="images/loading-bars.svg" width="48" height="48"/>
    </div>
</div>

<div id="wrapper-all">

    <div class="plot"></div>

    <div id="st-container" class="st-container">

        <nav class="st-menu st-effect-2">
            <ul class="side-menu">
    <li>
        <a href="./" class="cf">
            <span class="menu-icon icon-home"></span>
            <span class="menu-text">Home</span>
        </a>
    </li>
    <li class="menu-avatar">
        <a data-slide="about" class="special-anchor-direct cf menu-about">
            <span class="menu-avatar-pic"></span>
            <span class="menu-text">Sheng Yufan</span>
        </a>
    </li>
    <li class="menu-site">
        <a href="http://ameho.me" class="cf" target="_blank">
            <span class="menu-icon icon-palette"></span>
            <span class="menu-text">Introducting</span>
        </a>
        <span class="lang-label">EN</span>
    </li>
    <li class="menu-site">
        <a href="http://yufan.me" class="cf"  target="_blank">
            <span class="menu-icon icon-pencil"></span>
            <span class="menu-text">Blog &#38; Writing</span>
            <span class="lang-label">CN</span>
        </a>
    </li>
    <li class="menu-site">
        <a href="http://yufan.me/tag/study/" class="cf">
            <span class="menu-icon icon-code"></span>
            <span class="menu-text">Study &#38; Coding</span>
            <span class="lang-label">CN</span>
        </a>
    </li>
</ul>
        </nav>

        <!-- content push wrapper -->
        <div class="st-pusher">
            <div class="st-content">
                <div class="st-content-inner">

                    <!-- Site Nav Trigger -->
                    <div class="site-nav" id="st-trigger-effects">
                        <div class="nav-trigger trigger" data-effect="st-effect-2">
                            <span class="icon-list"></span>
                        </div>
                    </div>

                    <!-- Slide Nav -->
                    <div class="slide-nav cf">
                        <div class="prev-button special-anchor trigger">
                            <span class="icon-arrow-left"></span>
                        </div>
                        <div class="select-button trigger" data-slide="index">
                            <span class="icon-grid"></span>
                        </div>
                        <div class="next-button special-anchor trigger">
                            <span class="icon-arrow-right"></span>
                        </div>
                    </div>

                    <div class="slide-index">
                        <ul>
                            <li><a class="special-anchor home-button">Welcome</a></li>
                            <li><a data-slide="brief" class="special-anchor-direct">Brief</a></li>
                            <li><a data-slide="blog" class="special-anchor-direct">Blog</a></li>
                            <li><a data-slide="projects" class="special-anchor-direct">Projects</a></li>
                            <li><a data-slide="music" class="special-anchor-direct">Zzz FM</a></li>
                            <li class="list-end"><a data-slide="about" class="special-anchor-direct">About</a></li>
                        </ul>
                    </div>

                    <div class="slider">
                        <div class="slides">

                            <!-- Welcome -->
                            <div id="welcome" class="slide">
    <div class="info-trigger show-info">
        <a data-info="welcome">Welcome</a>
    </div>
    <div class="slide-wrapper" id="container-welcome">

        <!-- Start #info-welcome -->

        <div class="works-info" id="info-welcome">
            <div class="works-info-wrapper">
                <div class="works-info-content-wrapper">
                    <div class="works-info-content">
                        <p>Welcome to
                          <span style="color:#D05C5A;">Ameho.Me</span>!</p>
                        <p>This website exhibits a selected collection of
                          <span style="color:#FFB900;">Yufan</span>'s coding works since 2011 A.D.</p>
                        <p>
                          <span style="color:#FFB900;">Yufan</span> is currently a full-time j2ee developer and amateur front-end desinger.</p>
                        <div class="works-copyright">
                          <p>Click on
                            <span class="icon-list" style="display:inline-block;font-size:1.4em;vertical-align:middle;color:#fff;"></span> for external navigation.</p>
                          <p>Click on
                            <span class="icon-grid" style="display:inline-block;color:#fff;padding:0px 2px;"></span> for internal navigation.</p>
                          <p>Use
                            <span class="icon-arrow-left" style="display:inline-block;color:#fff;"></span> and
                            <span class="icon-arrow-right" style="display:inline-block;color:#fff;"></span> to travel between pages.</p>
                          <p>Touch control supported.</p>
                          <p>&copy; Yufan
                            2017. All rights reserved.</p>
                        </div>
                    </div>
                </div>
                <div class="close-info-window" data-info="welcome">
                    <span class="icon-cross"></span>
                    <span>Close</span>
                </div>
            </div>
        </div>

        <!-- End #info-welcome -->

        <div class="logo">
            <div id="site-logo"></div>
        </div>

    </div>
</div>

                            <!-- Brief -->
                            <div id="brief" class="slide">
    <div class="info-trigger show-info">
        <a data-info="brief">My Brief</a>
    </div>
    <div class="slide-wrapper" id="container-brief">

        <!-- Start #info-brief -->
        <div class="works-info" id="info-brief">
            <div class="works-info-wrapper">
                <div class="works-info-content-wrapper">
                    <div class="works-info-content">
                        <p><span style="color:#CEA335;">A thoughtful guy</span> living a <span style="color:#a29ebc;">simple life</span>.</p>
                        <p>Working for bread, studying for interests, and thinking for hope.</p>
                        <p>Having a dream to better others' lives since I was a child, nevertheless it's still a dream.</p>
                        <p>Have solid foundation in computer science, learned about above 6 programming languages for fun.</p>
                        <p>Usually use Java, JavaScript, HTML and CSS to realize my ideas.</p>
                        <div class="works-copyright">
                          <p>&copy; Yufan
                            2017. All rights reserved.</p>
                        </div>
                    </div>
                </div>
                <div class="close-info-window" data-info="brief">
                    <span class="icon-cross"></span>
                    <span>Close</span>
                </div>
            </div>
        </div>
        <!-- End #info-brief -->
        <div class="logo">
            <div class="brief-logo">
                <a id="brief-logo" class="trigger md-trigger" data-modal="brief"></a>
            </div>
        </div>

        <div class="md-modal md-effect-12" id="modal-brief">
            <div class="md-content">
                <button class="md-close">
                    <span class="icon-close"></span>
                </button>
                <div class="md-wrapper">
                    <div class="md-theme-info">
                        <div class="md-get-theme cf">
                            <a href="https://yufan.me/tag/study/" target="_blank" class="get-wordpress-theme">View Full</a>
                        </div>
                    </div>
                    <!-- Information -->
                    <div class="md-iframe">
                        <div class="browser-dot dot-red"></div>
                        <div class="browser-dot dot-yellow"></div>
                        <div class="browser-dot dot-green"></div>
                        <iframe src="https://yufan.me/tag/study/" id="iframe-brief" scrolling="no">
                            <div class="iframe-holder"></div>
                        </iframe>
                    </div>
                </div>
            </div>
        </div>
    </div>
</div>

                            <!-- Blog -->
                            <div id="blog" class="slide">
  <div class="info-trigger show-info">
    <a data-info="blog">My Blog</a>
  </div>
  <div class="slide-wrapper" id="container-blog">

    <!-- Start #info-blog -->

    <div class="works-info" id="info-blog">
      <div class="works-info-wrapper">
        <div class="works-info-content-wrapper">
          <div class="works-info-content">
            <p>
              <span style="color:#A8A2C2">Nevecoo</span> is an ideal ghost theme that I used on my weblog</p>
            <ul>
              <li>Responsive</li>
              <li>Ready for Retina</li>
              <li>Customizable</li>
              <li>5+ social network icons</li>
              <li>Design for ghost</li>
            </ul>
            <div class="works-copyright">
              <p>&copy; Yufan
                2017. All rights reserved.</p>
            </div>
          </div>
        </div>
        <div class="close-info-window" data-info="blog">
          <span class="icon-cross"></span>
          <span>Close</span>
        </div>
      </div>
    </div>

    <!-- End #info-blog -->

    <div class="logo">
      <div id="blog-logo" class="trigger md-trigger" data-modal="blog"></div>
    </div>
    <div class="md-modal md-effect-12" id="modal-brief">
      <div class="md-content">
        <button class="md-close">
          <span class="icon-close"></span>
        </button>
        <div class="md-wrapper">
          <div class="md-theme-info">
            <div class="md-get-theme cf">
              <a href="http://yufan.me/" target="_blank" class="get-ghost-theme">View Blog</a>
            </div>
          </div>
          <!-- Information -->
          <div class="md-iframe">
            <div class="browser-dot dot-red"></div>
            <div class="browser-dot dot-yellow"></div>
            <div class="browser-dot dot-green"></div>
            <iframe src="https://yufan.me/" id="iframe-brief" scrolling="no">
              <div class="iframe-holder"></div>
            </iframe>
          </div>
        </div>
      </div>
    </div>
  </div>
</div>

                            <!-- Projects -->
                            <div id="projects" class="slide">
    <div class="info-trigger show-info">
        <a data-info="projects">My Projects</a>
    </div>
    <div class="slide-wrapper" id="container-projects">

        <!-- Start #info-projects -->

        <div class="works-info" id="info-projects">
            <div class="works-info-wrapper">
                <div class="works-info-content-wrapper">
                    <div class="works-info-content">
                        <p>I am working on desgin a wellformed soa framework.</p>
                        <p>I am pretty sure there is gonna be a pretty good!</p>
                        <div class="works-copyright">
                          <p>&copy; Yufan
                            2017. All rights reserved.</p>
                        </div>
                    </div>
                </div>
                <div class="close-info-window" data-info="projects">
                    <span class="icon-cross"></span>
                    <span>Close</span>
                </div>
            </div>
        </div>

        <!-- End #info-projects -->

        <div class="logo">
            <div id="projects-logo" class="trigger"></div>
            <div id="projects-coming">
                <p>工事中 ...</p>
            </div>
        </div>
    </div>
</div>

                            <!-- Zzz FM -->
                            <div id="music" class="slide">

  <div class="info-trigger show-info">
    <a data-info="music">Zzz FM</a>
  </div>

  <div class="slide-wrapper" id="container-music">

    <!-- Start #info-music -->
    <div class="works-info" id="info-music">
      <div class="works-info-wrapper">
        <div class="works-info-content-wrapper">
          <div class="works-info-content">
            <p>
              <span style="color:#B3C69C;">Zzz FM</span> is a personal FM which inspired by <a href="https://github.com/Mooooooon/Musicoon" target="_blank">Musicoon</a></p>
            <p>I plagiarized the code and redesigned it as my own FM.</p>
            <div class="works-copyright">
              <p>Click on the
                <span style="color:#A0B951;">Play</span> icon to enjoy the music.</p>
              <p>Designed and coded by <a href="http://yufan.me">Yufan</a>.</p>
              <p>Aug 9th, 2015</p>
            </div>
          </div>
        </div>
        <div class="close-info-window" data-info="music">
          <span class="icon-cross"></span>
          <span>Close</span>
        </div>
      </div>
    </div>
    <!-- End #info-music -->

    <div class="logo">
      <div id="yabu-logo"></div>
      <div class="bamboo">
        <div class="trigger"></div>
      </div>
    </div>
  </div>
</div>

                            <!-- About Me -->
                            <div id="about" class="slide">
  <div class="info-trigger show-info">
    <a data-info="about">About Me</a>
  </div>
  <div class="slide-wrapper" id="container-resume">

    <!-- Start #info-about -->
    <div class="works-info" id="info-about">
      <div class="works-info-wrapper">
        <div class="works-info-content-wrapper">
          <div class="works-info-content">
            <p>Welcome to
              <span style="color:#D05C5A;">Ameho.Me</span>!</p>
            <p>This website exhibits a selected collection of
              <span style="color:#FFB900;">Yufan</span>'s coding works since 2011 A.D.</p>
            <p>
              <span style="color:#FFB900;">Yufan</span> is currently a full-time j2ee developer and amateur front-end desinger.</p>
            <div class="works-copyright">
              <p>Click on
                <span class="icon-list" style="display:inline-block;font-size:1.4em;vertical-align:middle;color:#fff;"></span> for external navigation.</p>
              <p>Click on
                <span class="icon-grid" style="display:inline-block;color:#fff;padding:0px 2px;"></span> for internal navigation.</p>
              <p>Use
                <span class="icon-arrow-left" style="display:inline-block;color:#fff;"></span> and
                <span class="icon-arrow-right" style="display:inline-block;color:#fff;"></span> to travel between pages.</p>
              <p>Touch control supported.</p>
              <p>&copy; Yufan
                2017. All rights reserved.</p>
            </div>
          </div>
        </div>
        <div class="close-info-window" data-info="about">
          <span class="icon-cross"></span>
          <span>Close</span>
        </div>
      </div>
    </div>

    <!-- End #info-about -->

    <!-- Start .logo -->

    <div class="logo">
      <div class="namecard" id="namecard">
        <div class="namecard-name">Sheng Yufan</div>
        <div class="namecard-title">
          <span>Developer</span>
          <span>&#38;</span>
          <span>Designer</span>
          <p>Beijing YeePay CO.,LTD.</p>
        </div>
        <div class="namecard-social">
          <a href="https://twitter.com/syhily" class="twitter" target="_blank">
            <span class="icon-twitter"></span>
          </a>
          <a href="https://plus.google.com/105473460238891340420" class="googleplus" target="_blank">
            <span class="icon-googleplus"></span>
          </a>
          <a href="http://weibo.com/outofregister" class="sina-weibo" target="_blank">
            <span class="icon-sina-weibo"></span>
          </a>
          <a href="https://github.com/syhily" class="github" target="_blank">
            <span class="icon-github"></span>
          </a>
        </div>
        <a class="view-resume md-trigger" data-modal="resume">View Resume</a>
        <a class="view-resume-small" href="http://yufan.me/author/yufan" target="_blank">View Resume</a>
      </div>
    </div>

    <!-- End .logo -->
    <div class="md-modal md-effect-12" id="modal-resume">
      <div class="md-content">
        <button class="md-close">
          <span class="icon-close"></span>
        </button>
        <div class="md-wrapper">
          <div class="resume-wrapper">
            <div class="resume-paper">
              <header class="resume-header">
    <h1 class="resume-name">Sheng <span>Yufan</span></h1>
    <h2 class="resume-desc">Developer with expertise in java web development</h2>
    <div class="resume-contacts">
        <table>
            <tr>
                <th>Web</th>
                <td><a href="http://ameho.me/#/about" target="_blank">http://ameho.me/#/about</a></td>
            </tr>
            <tr>
                <th>Email</th>
                <td><a href="mailto: syhily@gmail.com" target="_blank">syhily@gmail.com</a></td>
            </tr>
            <tr>
                <th>Phone</th>
                <td>86 13021226900</td>
            </tr>
        </table>
    </div>
</header>

<article class="resume-article cf">
    <main class="resume-col left">

        <section class="resume-section" id="resume-education">
            <h3 class="resume-title">Education</h3>
            <table class="resume-timeline">
                <!-- UWM -->
                <tr>
                    <th>2010 - 2014</th>
                    <td>
                        <h4>University of ShanDong</h4>
                        <h5>B.S. in Software Engineering</h5>
                        <h5>Double Major in Software Sciences</h5>
                        <div>
                            <p>Java Score: 96 / 100</p>
                            <p>Web Design: 90 / 100</p>
                        </div>
                    </td>
                </tr>
            </table>
        </section>

        <section class="resume-section" id="resume-experience">
            <h3 class="resume-title">Work Experience</h3>
            <table class="resume-timeline">

                <!-- badger innovations -->
                <tr>
                    <th>Summer 2014</th>
                    <td>
                        <h4>Beijing YeePay Corporation</h4>
                        <h5>Intermediate Java Engineer</h5>
                        <div>
                            <p>Full stack engineer in YeePay, developed our
                            <a target="_blank" href="http://open.yeepay.com">Open Platform</a>.</p>
                            <p>Eager to Learn, eager to catch the latest technology.</p>
                        </div>
                    </td>
                </tr>

                <!-- jinan liangzi -->
                <tr>
                    <th>Spring 2014</th>
                    <td>
                        <h4>JiNan LingZi Technology Corporation</h4>
                        <h5>Primary Java Engineer</h5>
                        <div>
                            <p>Learn the basic J2EE technology and developed some basic components.</p>
                            <p>Optimized official website's user interface.</p>
                        </div>
                    </td>
                </tr>

                <!-- freelance -->
                <tr>
                    <th>2011 - Present</th>
                    <td>
                        <h4>Freelance</h4>
                        <h5>Web Developer and Blogger</h5>
                        <div>
                            <p>Focus on Wordpress &#38; Ghost development.</p>
                            <p>A lot of interesting on Linux maintenance.</p>
                        </div>
                    </td>
                </tr>

            </table>
        </section>

        <section class="resume-section" id="resume-projects">
            <h3 class="resume-title">Projects</h3>
            <table class="resume-timeline">

                <!-- Transaction Routing -->
                <tr>
                    <th>Recent</th>
                    <td>
                        <h4>Transaction Routing</h4>
                        <h5>Developer and Architect</h5>
                        <div>
                            <p><strong>Transaction routing</strong> handle all the bank channels that have connected to our company. All the payment would pass througnt the <strong>transaction routing</strong> to find the best channel. </p>
                            <p>In order to achieve efficiency and low rates, <strong>transaction routing</strong> used a lot of technology.
                            Such as kafka, hadoop, dubble cache, dynamic programming algorithm.</p>
                        </div>
                    </td>
                </tr>

                <!-- Open Platform -->
                <tr>
                    <th>Spring 2015</th>
                    <td>
                        <h4>Open Platform</h4>
                        <h5>Developer | <a href="http://open.yeepay.com" target="_blank">http://open.yeepay.com</a></h5>
                        <div>
                            <p>The official website for a YeePay open platform. Main designer on document site and backend user operations center.</p>
                            <p>We design our YOP based on <a href="https://github.com/itstamen/rop" target="_blank">ROP</a>, and make a lot of modification on interceptor to implement multiply protocols. Such as hessian, json, etc.</p>
                        </div>
                    </td>
                </tr>

                <!-- SOA On Dubbo -->
                <tr>
                    <th>Autumn 2014</th>
                    <td>
                        <h4>Dubbo Development</h4>
                        <h5>Developer | <a href="https://github.com/syhily/dubbo-monitor" target="_blank">https://github.com/syhily/dubbo-monitor</a></h5>
                        <div>
                            <p>YeePay use dubbo to transfer from chaotic hessian invoke to SOA architecture, but we failed on ESB development.</p>
                            <p>As a member of SOA team, my primary job is invoke monitor and traffic migration. it's not easy, because dubbo castrated the main router algorithm. (Sadness)</p>
                        </div>
                    </td>
                </tr>

                <!-- Yufan.Me -->
                <tr>
                    <th>Summer 2011</th>
                    <td>
                        <h4>Yufan.Me</h4>
                        <h5>Developer and Writer | <a href="http://yufan.me" target="_blank">http://yufan.me</a></h5>
                        <div>
                            <p>A personal website that exhibits my hobbies and thoughts.</p>
                        </div>
                    </td>
                </tr>
            </table>
        </section>
    </main>
    <aside class="resume-col right">
        <section class="resume-section" id="resume-aboutme">
            <h3 class="resume-title">About Me</h3>
            <table class="sidebar-table">
                <tr>
                    <th>Name</th>
                    <td>Sheng Yufan</td>
                </tr>
                <tr>
                    <th>DOB</th>
                    <td>18/03/1992</td>
                </tr>
                <tr>
                    <th>Nationality</th>
                    <td>Chinese</td>
                </tr>
                <tr>
                    <th>Address</th>
                    <td>
                        <p>WanTong Center 23 Floor</p>
                        <p>ChaoWai Street No. 6</p>
                        <p>ChaoYang, Beijing 100020</p>
                    </td>
                </tr>
            </table>
        </section>
        <section class="resume-section" id="resume-courses">
            <h3 class="resume-title">SE Courses</h3>
            <table class="sidebar-table">
                <tr>
                    <td><b>Taken</b></td>
                </tr>
                <tr>
                    <td>Advanced Mathematics</td>
                </tr>
                <tr>
                    <td>Advance Programming Language (Java)</td>
                </tr>
                <tr>
                    <td>Personal Software Process (PSP)</td>
                </tr>
                <tr>
                    <td>Data Structure (C++)</td>
                </tr>
                <tr>
                    <td>Computer Networks</td>
                </tr>
                <tr>
                    <td>Software Engineering</td>
                </tr>
                <tr>
                    <td>Principles of Computer Composition</td>
                </tr>
                <tr>
                    <td>Intro to Algorithm</td>
                </tr>
                <tr>
                    <td>Compiler Theory</td>
                </tr>
                <tr>
                    <td>Digital Image Processing</td>
                </tr>
                <tr>
                    <td>Discrete Mathematics</td>
                </tr>
                <tr>
                    <td>Computer Graphics</td>
                </tr>
            </table>
        </section>
        <section class="resume-section" id="resume-skills">
            <h3 class="resume-title">Skills</h3>
            <table class="sidebar-table">
                <tr>
                    <th>Java</th>
                    <td>
                        <div class="progress-bar">
                            <div class="progress" data-percent="80" style="width:80%;">8/10</div>
                        </div>
                    </td>
                </tr>
                <tr>
                    <th>Groovy</th>
                    <td>
                        <div class="progress-bar">
                            <div class="progress" data-percent="70" style="width:70%;">7/10</div>
                        </div>
                    </td>
                </tr>
                <tr>
                    <th>PHP</th>
                    <td>
                        <div class="progress-bar">
                            <div class="progress" data-percent="60" style="width:60%;">6/10</div>
                        </div>
                    </td>
                </tr>
                <tr>
                    <th>HTML</th>
                    <td>
                        <div class="progress-bar">
                            <div class="progress" data-percent="90" style="width:90%;">9/10</div>
                        </div>
                    </td>
                </tr>
                <tr>
                    <th>CSS</th>
                    <td>
                        <div class="progress-bar">
                            <div class="progress" data-percent="80" style="width:80%;">8/10</div>
                        </div>
                    </td>
                </tr>
                <tr>
                    <th>Javascript</th>
                    <td>
                        <div class="progress-bar">
                            <div class="progress" data-percent="70" style="width:70%;">7/10</div>
                        </div>
                    </td>
                </tr>
                <tr>
                    <th>Shell</th>
                    <td>
                        <div class="progress-bar">
                            <div class="progress" data-percent="60" style="width:60%;">6/10</div>
                        </div>
                    </td>
                </tr>
            </table>
        </section>
    </aside>
</article>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</div>
                        </div> <!-- END .slides -->
                    </div> <!-- END .slider -->
                </div> <!-- END .st-content-inner -->
            </div> <!-- END .st-content -->
        </div> <!-- END .st-pusher -->
    </div> <!-- END #st-container -->
</div> <!-- END #wrapper-all -->

    <!-- JS Libraries -->
    <script src="js/jquery.min.js" type="text/javascript"></script>
    <script src="js/modernizr.custom.js" type="text/javascript"></script>
    <script src="js/jquery.mousewheel.js" type="text/javascript"></script>
    <script src="js/jquery.easing.1.3.min.js" type="text/javascript"></script>
    <script src="js/jquery.address.min.js" type="text/javascript"></script>
    <script src="js/jquery.mobile.custom.min.js" type="text/javascript"></script>
    <script src="js/perfect-scrollbar.js" type="text/javascript"></script>
    <script src="js/coffee.js" type="text/javascript"></script>
    <!-- Site JS -->
    <script src="js/min/all-min.js" type="text/javascript"></script>
    <script src="js/sidebarEffects.js" type="text/javascript"></script>
</body>
</html>

