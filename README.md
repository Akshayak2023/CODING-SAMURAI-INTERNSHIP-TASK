# CODING-SAMURAI-INTERNSHIP-TASK
it is a task of intership

<!DOCTYPE html>
<html lang="en">
<head>
  
    <title>Document</title>
    <link rel="stylesheet" href="i.css">
</head>
<body>
    <header>
        <nav>
            <div class="left"> Akshay protfolio</div>
       <div class="right">
        <ul>
           <li><a href="">Home</a></li>
            <li><a href="">About Me</a></li>
            <li><a href="">Projects</a></li>
            <li><a href="">Contact me</a></li>
        </ul>
       </div>
        </nav>
    </header>

<main>
    <section class="firstsection">
        <div class="leftsection">
            Hi. My name is
            <span class="purple">Akshay</span>
            <div>and I am a passionate</div>
             <span id="element"></span>
        </div>
        <div class="rightsection">
          <img src="https://png.pngtree.com/png-vector/20240309/ourmid/pngtree-developers-are-coding-programs-on-computers-programmers-are-analyzing-data-png-image_11902650.png" alt="">
        </div>
    </section>
    <hr>
    <div class="secondsection">
        <h1>About Me</h1>
        <hr>
        <p>Hello! I'm a passionate and detail-oriented web developer with a strong foundation in front-end technologies like HTML, CSS, JavaScript, and React. I love building responsive, user-friendly websites that not only look great but also perform efficiently across all devices. My journey into web development began out of curiosity and quickly turned into a deep interest in creating intuitive digital experiences. I enjoy solving real-world problems through clean code, creative thinking, and continuous learning.

Whether working on personal projects or collaborating in a team, I’m always committed to writing clean, maintainable code and improving user experience. I also keep myself updated with the latest web trends and tools to ensure I'm always growing as a developer.

</p>

    </div>
    <div id="projects">
       <h1>Projects</h1>
       <hr>
       <h2> 1 - Web page of blog making</h2>
       <p>It is a blog making web page for making a blog and the HTML , CSS  are used to create it. </p>
       <h4>Key Features- 1 - I used HTML for create it.  </h4>
       <h4>Key Features- 2 - I used CSS for create it. </h4>
      
     <hr>
     <h2>2 - Create an Instagram like button  </h2>
     <p>it is Instagram like button which is display on the screen when double click on the screen using DOM (Document Object Model) manipulation</p>
     <h4>Key Features- 1 - I used HTML for create it.</h4>
     <h4>Key Features- 2 - I used CSS for create it.</h4>
      <h4>Key Features- 3 - I used JS and DOM for create it.</h4>
      
    </div>

    <div id="contact">
        <h1>Contact</h1>
        <hr>
        <h1> It is my contact details for contact me </h1> 
     <h4>Phone number - 0000-0000</h4>
      
     <h4>E-mail-akvhkvhdgjk20558@gmail.com</h4>
    </div>
</main>
    <script src="i.js"></script>
    <script src="https://unpkg.com/typed.js@2.1.0/dist/typed.umd.js"></script>
    <script>
    var typed = new Typed('#element', {
      strings: ['Graphics Designer', 'Web developer'],
      typeSpeed: 50,
    });
  </script>
</body>
</html>


css




*{
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html, body {
    height: 100%;
    width: 100%;
}

body{
background-color: rgb(1, 1, 46);
color: white;
}

nav{
     background-color:rgb(13, 13, 77); 
    display: flex;
    justify-content: space-around;
    align-items: center;
 height: 100px;
}


nav ul{
    display: flex;
    justify-content: center;
}

nav ul li{
    list-style:none;
    margin: 0 23px;
}
  nav ul li  a{
    text-decoration: none;
  color: white;
} 
nav ul li  a:hover{
    color: rgb(174, 174, 243);
    font-size: 1.02rem
}
.left{
    font-size: 2.5rem;
}
.firstsection{
    display: flex;
    justify-content: space-around;
    align-items: center;
margin: 90px 0;
}

.leftsection{ 
     height: 500px;
     font-size: 2.8rem;
     
}
.purple{
    color: rgb(164, 101, 224);
}
#element{
    color: rgb(164, 101, 224);
}
.firstsection >div{
    width: 30%;
}

.rightsection{
    height:550px;
        /* background-color: red;   */
}
.rightsection img{
width: 500px;

}
hr{
    background-color:rgb(160, 160, 240); 
    height: 3px;
    border: 0;
    margin: 40px 80px;
}

.secondsection{
  max-width: 80vw;
    margin: auto;
    height: 50vh;
}
.secondsection h1{
    margin: 20px;
  padding: 20px;
  font-size: xx-large;
}
.secondsection p{
    margin: 20px;
    font-size:1.3rem;
    font-weight: 550;
     display: flex;
     justify-content: center;
    line-height: 30px;
}
.secondsection hr{
     background-color:rgb(160, 160, 240); 
    height: 3px;
    border: 0;
     margin: 20px 80px; 
    
}

#projects {
    max-width: 80vw;
    margin: auto;
    height: 38vh;
     
}

#projects h1{
    margin: 20px;
  padding: 20px;
  font-size: xx-large;
}

#projects p{
    margin: 20px;
    font-size: large;
}

#projects h4{
padding: 20px;
font-size: 1.1rem;
font-weight: 400;
}

#contact{
      max-width: 80vw;
    margin: auto;
    height: 45vh;
        padding-top: 35rem;
        line-height: 25px;
}




