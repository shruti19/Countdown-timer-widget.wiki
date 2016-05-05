Welcome to the Countdown-timer-widget wiki!

While searching for countdown plugins, we find results where its hard to customise the clock/timer and there is too much code to look into. You might want to see only Hours, Minutes and Seconds countdown or you may want Days, Hours, Minutes and Seconds countdown. But whenever you tried to comment out some code the result was messed.

I was once stuck in a similar situation, I knew this should be lot easier than what was available on web. Well here is what I had made as a fresher. 3 years later I came across the same requirement of implementing a countdown timer. I already had it ready !!

I am sharing the same with you and hope you find it useful. You are free to choose among D/H/M/S or H/M/S or M/S. All you will have to do is comment out the appropriate canvas from html (demo.html) and set appropriate date in sweep_countdown.js

> var target_date = new Date("Thu May 28 2016 17:47:54 GMT+0530 (IST)").getTime();