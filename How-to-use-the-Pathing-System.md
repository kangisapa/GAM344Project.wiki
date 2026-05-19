# introduction

All creeps in the game follow a spline, which is a sort of line that goes between mutliple points from a starting poing and an ending point. Unity calls these points knots. 

# How to create a spline
To create the splines for the map do the following:
  <br/>1. Select the path object in the game heiarchy<br/>
<img width="186" height="177" alt="image" src="https://github.com/user-attachments/assets/f7148eee-4445-415b-a600-851b804d5720" />
  <br/>2. In the inspector window, click on the little "+" icon to create a new spline. (a path that the creep can follow). Make sure to also have the spline tool selected to easily modify the splines in the scene.<br/>
<img width="596" height="278" alt="image" src="https://github.com/user-attachments/assets/7a06a48a-7509-44a4-b291-b32e310c9524" />
<img width="248" height="278" alt="image" src="https://github.com/user-attachments/assets/c382005e-8b86-4c88-9f7d-433af71d6656" />
  <br/>3. continue clicking the "+" button to add more points to the spline<br/>
<img width="720" height="480" alt="2026-05-04 14-19-35(2)" src="https://github.com/user-attachments/assets/c2f10155-2cb7-4986-b4e6-4e4ee9566214" />
# How to add more splines to our path controller  
<br/>Once you have the first spline completed, just repeat steps 2 -> 3 to add more splines. Just remember to remove all the previous points since unity copies the previous element.<br/>
<img width="720" height="480" alt="2026-05-04 14-26-01" src="https://github.com/user-attachments/assets/aeaf555f-8135-498e-9e8b-a044a2e9592b" />