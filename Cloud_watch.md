## Cloud Watch:

Cloud Watch is nothing but the monitoring tool that provide realtime monitoring which is use to monitor AWS resources. such as health check, Cpu utilization, Memory utilization.

It collect & track matrix.
It collect monitor & Store logs.
Monitor AWS event.
Create Alarm.

Cloud Watch Alarm:

1. OK:
If the current value goes below threshold value.

2. In Alarm:
If the current value goes above threshold value.

3. Insufficient data:
It still collecting the data.


## Amazon CloudWatch Events:

CloudWatch Events is a service that automatically detects events and triggers actions based on them.

When an EC2 instance starts or stops, CloudWatch Events it detects and sends a notification through SNS.

## CloudWatch.
First, we create an SNS topic and subscribe our email. Then we create a CloudWatch Alarm, In which we can define the metric, EC2 Instance ID and threshold value, such as CPU utilization above 80%. If the load goes above threshold value, then alarm will trigger. which means it goes to InAlarm State, and target will trigger and then send notification through SNS.

## CloudWatch Event.

We goto event bridge and create rule, then setup a multiple action target. target lets say SNS topic. if any event occur the target will trigger and send notification through SNS.




<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/4004ef61-df3d-411f-8f9d-d030112a4b67" />


<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/d0731afa-d061-43f9-813f-cdc8a01d3c1f" />


<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/954af539-a940-405d-8fcd-8684f932648c" />


<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/6fe26131-24bc-4c21-8d35-55347ed3b2ca" />



## Cloud Watch Events:
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/d38b22fa-b1c9-4230-b726-c24456a5d5ab" />



<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/303ce53d-86b8-44a2-9e1e-49195cf4b1af" />



## Cloud Watch Logs.
<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/88f22ead-2352-4a09-8d9b-0deffbaebb27" />


<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/b5e6b952-e47e-4fce-8afd-45f8572ada2d" />



<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/b7c29aae-9dd8-4be8-a017-623513b7dea5" />

<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/71c9421c-0ebb-4754-adc1-76ad828652a9" />




