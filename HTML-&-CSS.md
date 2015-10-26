# HTML
    <!DOCTYPE html>
    <html>
    <head>
    <title>
    <body>
    <h1> (through 6)
    <p> paragraph
    <a href = "link.com" > txt user sees </a>
    <img src="url" alt="photo description">
    <a href="website URL"><img src="picture URL" /></a>
    <ol> ordered list
    <li> list element
    <ul> unordered list
    <!-- comment -->
    <h2 style="font-size: 12px; red text-align: center">
      --> color, font-size, font-family, background-color, text-align
    <em> italicize 
    <strong> bold
    <table>
     --> <tr> row; <td> table data (goes in row essentially column); <thead>; <th>
     --> <th colspan="3">
    <div>
    <span> tags only elements between span blocks
    <link type= 'text/css' rel='stylesheet' href='file.css' /> goes in head

  <form action="/some-action">  :: pushes it to database
    <input type="text" placeholder="cat photo URL">  :: takes user input
  </form>
  
  _________________ Freecodecamp Example w/ form and checkboxes:
  <form action="/submit-cat-photo">
    <label><input type="radio" name="indoor-outdoor"> Indoor</label>
    <label><input type="radio" name="indoor-outdoor"> Outdoor</label>
    <label><input type="checkbox" name="personality"> Loving</label>
    <label><input type="checkbox" name="personality"> Lazy</label>
    <label><input type="checkbox" name="personality"> Crazy</label>
    <input type="text" placeholder="cat photo URL" required>
    <button type="submit">Submit</button>
  </form>


# CSS
    selector {
        property: value;
    }
    /*I'm a comment!*/
    hex color palette
    em instead of px the same across screen sizes
    border-radius - rounds corners of border
    * {color: red} selects every element on pg
    div > p { /* Some CSS */ } grabs only direct children of element with nothing in between
    <tab class='name'> .name {css}
    <tab id='name'> #name {css}
    selector:pseudo-class_selector {
        property: value;
    }
    hover, visited, first-child, nth-child(#)

    https://s3.amazonaws.com/codecademy-blog/assets/ae09140c.png

    tag {display: block, inline-block, inline, none}
    
   .class-name {color:color-name !important} :: !important --> makes it so not-overridden 
  
    margin-top: /*some value*/
    margin-right: /*some value*/
    margin-bottom: /*some value*/
    margin-left: /*some-value*/  
    OR 
    margin: 1px 2px 3px 4px

    tag {float: right or left} (moves image to R or L)
    tag {clear: R L or both} (clears image so doesnt hit other images on pg)

The first type of positioning is absolute positioning. When an element is set to position: absolute, it's then positioned in relation to the first parent element it has that doesn't have position: static. If there's no such element, the element with position: absolute gets positioned relative to <html>. AKA moves in relation to parent object!!

Relative positioning is more straightforward: it tells the element to move relative to where it would have landed if it just had the default static positioning.

Fixed positions --> glues object to screen so as scroll stays in same spot

Hexcolors = RGB format so first two digits are red second two green and last two Blue
