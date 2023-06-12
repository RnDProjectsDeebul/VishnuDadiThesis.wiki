
## Updates: May 31, 2023
* Took sometime to understand raw capture data from the app. Now completely know the meaning of each value in the CSVs+jsons. 
* Written some scripts to extract the data we need and created separate CSVs.
* Completed proposal corrections and sent it to prof.Hassan. waiting for her reply for the signature on registration form.
* Worked on visual odom part. results are bad. or lets say very noisy. If you want to see and comment/discuss on it, lets meet this week once.
* Currently working on fusing imu + odom + GSP, and will see how stable the pose trajectory is.

## Updates: June 8, 2023
* I tried to improve the VO output using different feature extractors( SIFT, ORB, LK_SHI), but trajectory path is not as expected.
* I know i don't have ground truth to exactly comment on the trajectory path, but the crop row is a straight line, but the trajectory is making circle when using feature extractors like SIFT. I am taking based on that. 
* At the moment i am still trying to fuse GPS and IMU data. (Fact that GPS gives (XYZ) and IMU gives (XYZRPY) is confusing me to think about Gaussian noise)I thought of meeting you once I figure this out. Thats why i didn't pinged you on Monday.