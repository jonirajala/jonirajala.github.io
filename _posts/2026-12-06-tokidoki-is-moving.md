---
title: "tokidoki is moving"
summary: "soft take off happened"
image: /assets/images/robo.jpeg
image_alt: "Tokidoki’s robot arm mounted on a rolling cart in a kitchen."
---

Since summer i have been playing around with the so-arm101. Stacking blocks, sorting sticks, moving blocks into a bins... But as long as the arm is stuck in my table i can't eat dinner there and the arm is not able to do anything actually cool. I want the robot to brew my coffee and wash my clothes. 

Of course i could have just bought a nice robot for couple thousand dollars but that would have meant i need to bow to big robotics (or i thought i could save a lot of money by building my own but i dont think thats what ended up happening).

Tokidoki is very heavily inspired by [XLeRobot](https://github.com/Vector-Wangel/XLeRobot). Biggest differences are we only have single arm for now and XLeRobot base is replaced by two wheels. Most tasks in my house you are able to perform with just a single arm which i think makes most of the task much easier. 

[Go checkout the docs](https://github.com/jonirajala/tokidoki-robot/tree/main)

<p>
  <img src="/assets/images/front.jpg" width="32%" alt="Front">
  <img src="/assets/images/side.jpg" width="32%" alt="Side">
  <img src="/assets/images/bottom.jpg" width="32%" alt="Underside: the wheel modules and their mount">
</p>

Its mostly just Ikea cart, goBILDA wheel pack, so-arm101, wireless power station and a webcam soldered together. Total costs are something around 500-700e.

To be fair it came up much better than i expected. Some of the measurements are little bit off but it moves and moves straight. It will work nicely for the first prototype. Mostly due to missing vertical movement it can't perform all the tasks in my house but enough that will confirm the recipe.

Couple things that we need to change into the next version:
- Vertical movement for the base / arm to reach more places
- Better overhead cam or lidar? (with just current cam automatic navigation / slam is not that stable)
- Bigger frontwheels (the ikea cart wheels are too small and have hard time going over rugs)
- Motors are way too loud for some reason
- Replace the macbook with rasperrypi
