Welcome to the Countdown-timer-widget wiki!

While searching for countdown plugins, we find results where its hard to customise the clock/timer and there is too much code to look into. You might want to see only Hours, Minutes and Seconds countdown or you may want Days, Hours, Minutes and Seconds countdown. But whenever you tried to comment out some code the result was messed.

I was once stuck in a similar situation, I knew this should be lot easier than what was available on web. Well here is what I had made as a fresher. 3 years later I came across the same requirement of implementing a countdown timer. I already had it ready !!

I am sharing the same with you and hope you find it useful (when you look back at the code you wrote months ago you realise it is not the best and can be improved. I have but shared the code as it is adding some documentation. You can try for more perfection as it suits you).

![Sweep countdown timer](https://github.com/shruti19/Countdown-timer-widget/blob/master/how-it-looks.png)

### Good News
* With this timer you are free to choose among D/H/M/S or H/M/S or M/S. All you will have to do is comment out the appropriate canvas from html (demo.html) and set appropriate date in sweep_countdown.js
`var target_date = new Date("Thu May 28 2016 17:47:54 GMT+0530 (IST)").getTime();` 

* Easily customizable dials - colors, text, border (explained below).
* Write your own function to define what to do when times up and trigger inside _times up_ block! In default settings, the timer shows a colorful text message. 

![Times up!](https://github.com/shruti19/Countdown-timer-widget/blob/master/upon-time-up.png)

### **sweep_countdown.js**
Notice parameters in  

`drawTimer(canvas, max_limit, time_variable, str, border_color, fill_color, text_color, c)`

This is invoked one time each for days, hours, minutes and seconds clock respectively. You can pass different arguments and experiment how your clock changes.
Note: Do not change parameters - canvas and c - as these define the clock and their values have been set earlier in the script.

>* **canvas**:  HTML canvas element.
>* **max_limit**: With this arc length or sweep limit is calculated for each clock. [days:30,hours:24,minutes:60,seconds:60 ]
>* **time_variable**: Time left in days, hours, minutes or seconds for different clocks.
>* **str**: This is the label you may want to show in your clock. Values like - "Hours", "Days" etc. You may pass "" if you do not wish to apply label.
>* **border_color**: Color of progressive arc. Values like "#ccc", "green" etc. 
>* **fill_color**: Inside color of clock. 
>* **text_color**: Color of text/label you specified with _str_ earlier.
>* **c**: This is the 2d context of canvas element.

**Arc length**
`2*Math.PI*time_variable/max_limit`  

2.pi.r = 360 deg arc ..(1)  
if calculating arc length in days clock:  
24 hrs = 360 deg  
=> x hrs = 360*x/24 deg ..(2)  
hence for x hrs, arc length from (1) and (2) is: 
`2.pi.x/24`

**Customise what to do when countdown ends:**  

demo.html:  
`<canvas id="date_reached" style="width=100%; display:none;"></canvas>`

sweep_countdown.js:  
`f.fillStyle=gradient;`  
`f.fillText("We Just Launched!",10,47);`  

`if(days==0 && hours==0 && minutes==0){  
     $("#dials").css('display', "none");  
     $("#date_reached").css('display', "block");  
     clearInterval(interval);	
  }`