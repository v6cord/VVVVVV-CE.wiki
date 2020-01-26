This is a list of script commands added in VVVVVV: Community Edition, sorted by alphabetical order.

# `customactivityzone`

`customactivityzone(x,y,w,h,color,script)` -> next line

Creates a custom activity zone whose hitbox starts at *x*,*y* in pixels, and is *w* pixels wide and *h* pixels tall, with a given pre-defined color. The prompt goes on the line after this command. When Enter is pressed inside the activity zone, the given `script` will be run.

The `color` values you can use are:

 - `red`
 - `orange`
 - `yellow`
 - `green`
 - `cyan`
 - `blue`
 - `purple` or `pink` (both are pink)
 - `white`
 - `gray`

If the color given is not one of these, the color will default to gray.

**Examples**

```
customactivityzone(100,100,100,100,blue,this)
This is the prompt
```

will create a blue 100-by-100-pixel activity zone at 100,100 with the prompt "This is the prompt" which runs the script *this* when Enter is pressed on it.
