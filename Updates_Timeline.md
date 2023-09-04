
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

## Updates: June 22, 2023
* Trained three different object detection models on tomato-crop dataset. Three models by changing epochs, single vs multi-gpu, augmentation techniques. 
* Created object detection, train and test performance plots. 
* Trained ArUco marker dataset for object detection. created train and test plots.
* Read about sustainable development goals and wrote problem statement in report.
* Modified the corrections in proposal sent by Prof.Hassan and waiting for her further reply.

## Updates: July 7, 2023
* Modified proposal with the second round of corrections, created block-diagrams to explain the mapping pipeline better in problem statement and added plots and to the proposal and finalized it.
* Sent final proposal to both the professors along with thesis registration form. 
* Started writing background and related work chapters of the report. 
* Created GPS and IMU individual sensor noise reduction parts using EKF and created plots.
* Have to discuss EKF design decisions taken for this individual sensor noise filtering part.

## Updates: July 14, 2023
* Registered officially for the master thesis and mad appointment with prof.Hassan for progress update meeting.
* Worked on ROS package to integrate object detector and tracker which is updated on a separate repo. 
* Tried converting the object detention model to ONNX model and then later to tensorrt model and tested the ROS2 package created.
* Half way through the second chapter of the report. 

## Updates: July 28, 2023
* Completed background and related work chapters in the report.
* Reading about sensor fusion of IMU and GPS. Tried building first filter and created some plots. Have to discuss about the decisions.
* Working on the environment setup for tensorrt model conversion on Jetson Nano and Jetson Orin. Facing issused with CUDA and CDNN. 
* Started writing data curation/ collection section in the report and Methodology section of the report.

## Updates: August 11, 2023
* Completed Data curation sections and half way through methodology section.
* Reading more about sensor fusion part using Filterpy and its book. Have to change the design decisions with new information I understood form the book.
* Still struggling with the environment issues of Jetson nano and Jetson Orin.
* Created final map ground truths using the meta data we have about the fields and plotted the points on Open street map and generated some images for the report. 

## Updates: August 25, 2023
* Started solution and evaluation chapters in the report and writing about object detection results. 
* Met professor on August 15, and gave updates on current progress till date. 
* Trying to implement the suggestions on sensor fusion that professor gave. 
* Tensorrt model inference time experiments, planning done on the same meeting with professor.
* Completed environment setup using Docker and created trt files for inference.
* working on the scripts for the inference time to accuracy experiments. 

## Updates: September 1. 2023
* EKF fusion did with IMU and GPS. Omitting VO in fusion due to bad performance.
* Met prof.Hassan and talked about VO, got new inputs to test.
* Tensorrt models inference and mAP test scripts completed, staring to run the inferences this week. 
* Problem with UKF fusion, couldn't figure out why too much non-linearity in trajectory. 
* Report started Evaluation chapter. ( evaluation results and conclusion chapters are left)
