**Question**

I am getting the following error even though the file exists:

![launch executable picture2](https://github.com/user-attachments/assets/efd99e60-d901-455a-812f-c96d2acc6657)
<p align="center"><img src="https://github.com/user-attachments/assets/68831dcd-2c3f-4d46-8808-3f715df262af"></p>

**Answer**

Did you check if talker.py is added to the entry_points in setup.py? i.e can you ros2 run the file or does that also fail?