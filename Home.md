 ****combined selector**** 
a.active =>anchor element which has a class active
if you put a white space between a .active =>which means ->
a is a parent of the element of active class
we can combine an id=>a#id

a.active {
  color: purple;
}
``````
/* combined class */
.main-section {
  height: 800px;
  border: 1px solid #ccc;
  padding: 16px;
}

<nav>
      <a href="#intro" class="active">Intro</a>
      <a href="#outro">Outro</a>
    </nav>
    <section id="intro" class="main-section highlighted">
      <p>This is the intro section.</p>
    </section>
    

**box-shadow **
giving the shadow to the box
box-shadow:x-axis,y-axis,blur,spread color*/
.highlighted-plan {
  background: green;
  color: white;
  box-shadow: 2px 2px 2px 2px grey;
}

