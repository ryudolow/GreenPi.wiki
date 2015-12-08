#Running Program Serial Output
##Setting

Moisture Threshold : 120

*Sprinkler will on whenever the Threshold is more than 120

Email Alert Frequency : 100 secs (For demonstration)

*Email alert will send in interval of 100 secs, regardless of moisture level to prevent spamming of emails.

Ubidots Output after the project

![](http://i1078.photobucket.com/albums/w492/Alex_Low_Wai_Yee/AlertEvery100secs_zpsferz52fd.png)

```ruby
Requesting Ubidots token
 Arduino:Moisture_Level:  113
Sprinkler Off
 Arduino:Moisture_Level:  113
Sprinkler Off
 Arduino:Moisture_Level:  113
Sprinkler Off
 Arduino:Moisture_Level:  113
Sprinkler Off
 Arduino:Moisture_Level:  191         
Alert Sent: Alert Delay Counting Started    
          #Moisture level exceeded threshold. Email sent. Alert counter is started.
Alert Delay Counting:  3.24293804169   
Sprinkler On :  1  sec                      
          #Moisture level exceed threshold. Sprinkler is triggered.
Mosture:  188
Sprinkler On :  2  sec
Mosture:  186
Sprinkler On :  3  sec
Mosture:  185
Sprinkler On :  4  sec
Mosture:  184
Sprinkler On :  5  sec
Mosture:  183
Sprinkler On :  6  sec
Mosture:  183
Sprinkler On :  7  sec
Mosture:  183
Sprinkler On :  8  sec
Mosture:  182
Sprinkler On :  9  sec
Mosture:  182
 Arduino:Moisture_Level:  182
Alert Delay Counting:  30.1910159588          
           #Alert counter continued. No alert sent.
Sprinkler On :  1  sec                        
           #Moisture level exceed threshold. Sprinkler is triggered.
Mosture:  182
Sprinkler On :  2  sec
Mosture:  182
Sprinkler On :  3  sec
Mosture:  181
Sprinkler On :  4  sec
Mosture:  182
Sprinkler On :  5  sec
Mosture:  181
Sprinkler On :  6  sec
Mosture:  181
Sprinkler On :  7  sec
Mosture:  181
Sprinkler On :  8  sec
Mosture:  181
Sprinkler On :  9  sec
Mosture:  181
 Arduino:Moisture_Level:  181
Alert Delay Counting:  57.0350439548      
        #Alert counter continued. No alert sent.
Sprinkler On :  1  sec                    
        #Moisture level exceed threshold. Sprinkler is triggered.
Mosture:  181
Sprinkler On :  2  sec
Mosture:  181
Sprinkler On :  3  sec
Mosture:  181
Sprinkler On :  4  sec
Mosture:  181
Sprinkler On :  5  sec
Mosture:  181
Sprinkler On :  6  sec
Mosture:  180
Sprinkler On :  7  sec
Mosture:  180
Sprinkler On :  8  sec
Mosture:  180
Sprinkler On :  9  sec
Mosture:  180
 Arduino:Moisture_Level:  180
Alert Delay Counting:  83.8826398849      
          #Alert counter continued. No alert sent.
Sprinkler On :  1  sec                    
          #Moisture level exceed threshold. Sprinkler is triggered.
Mosture:  180
Sprinkler On :  2  sec
Mosture:  180
Sprinkler On :  3  sec
Mosture:  180
Sprinkler On :  4  sec
Mosture:  179
Sprinkler On :  5  sec
Mosture:  179
Sprinkler On :  6  sec
Mosture:  179
Sprinkler On :  7  sec
Mosture:  179
Sprinkler On :  8  sec
Mosture:  179
Sprinkler On :  9  sec
Mosture:  179
 Arduino:Moisture_Level:  179               
Alert Delay Counting:  110.834161997                      
          #Alert counter More than 100 secs.
Alert Delay Counting Ended. Waiting to send Alert Again   
          #Alert counter stop. Waiting to send alert.
Sprinkler On :  1  sec                                    
          #Moisture level exceed threshold. Sprinkler is triggered.
Mosture:  179
Sprinkler On :  2  sec
Mosture:  178
Sprinkler On :  3  sec
Mosture:  178
Sprinkler On :  4  sec
Mosture:  178
Sprinkler On :  5  sec
Mosture:  178
Sprinkler On :  6  sec
Mosture:  178
Sprinkler On :  7  sec
Mosture:  178
Sprinkler On :  8  sec
Mosture:  178
Sprinkler On :  9  sec
Mosture:  178
 Arduino:Moisture_Level:  178
Alert Sent: Alert Delay Counting Started        
         #Alert counter started again. Sent alert
Alert Delay Counting:  3.18755197525
Sprinkler On :  1  sec                          
         #Moisture level exceed threshold. Sprinkler is triggered.
Mosture:  178
Sprinkler On :  2  sec
Mosture:  178
Sprinkler On :  3  sec
Mosture:  128
Sprinkler On :  4  sec
Mosture:  132
Sprinkler On :  5  sec
Mosture:  136
Sprinkler On :  6  sec
Mosture:  252
Sprinkler On :  7  sec
Mosture:  79
Moisture Max Reached: Stop Sprinkler         
           #Moisture level below threshold. Sprinkler is OFF.
 Arduino:Moisture_Level:  81
Alert Delay Counting:  23.7768690586         
           #Alert counter continued. No alert is allowed.
Sprinkler Off
 Arduino:Moisture_Level:  81
Alert Delay Counting:  26.6507439613         
          #Alert counter continued. No alert is allowed.
Sprinkler Off
 Arduino:Moisture_Level:  82
Alert Delay Counting:  29.4959590435
Sprinkler Off
 Arduino:Moisture_Level:  82
Alert Delay Counting:  32.3885838985
Sprinkler Off
 Arduino:Moisture_Level:  83
Alert Delay Counting:  35.2212269306
Sprinkler Off
 Arduino:Moisture_Level:  84
Alert Delay Counting:  38.0874300003
Sprinkler Off
 Arduino:Moisture_Level:  84
Alert Delay Counting:  40.955477953
Sprinkler Off
 Arduino:Moisture_Level:  84
Alert Delay Counting:  43.7805559635
Sprinkler Off
 Arduino:Moisture_Level:  84
Alert Delay Counting:  46.6441829205
Sprinkler Off
 Arduino:Moisture_Level:  85
Alert Delay Counting:  49.4043550491
Sprinkler Off
 Arduino:Moisture_Level:  85
Alert Delay Counting:  52.2401590347
Sprinkler Off
 Arduino:Moisture_Level:  85
Alert Delay Counting:  55.0691421032
Sprinkler Off
 Arduino:Moisture_Level:  85
Alert Delay Counting:  57.9001150131
Sprinkler Off
 Arduino:Moisture_Level:  85
Alert Delay Counting:  60.6417889595
Sprinkler Off
 Arduino:Moisture_Level:  85
Alert Delay Counting:  63.3838350773
Sprinkler Off
 Arduino:Moisture_Level:  85
Alert Delay Counting:  66.2539029121
Sprinkler Off
 Arduino:Moisture_Level:  85
Alert Delay Counting:  69.0722520351
Sprinkler Off
 Arduino:Moisture_Level:  85
Alert Delay Counting:  71.8317890167
Sprinkler Off
 Arduino:Moisture_Level:  85
Alert Delay Counting:  74.6216640472
Sprinkler Off
 Arduino:Moisture_Level:  85
Alert Delay Counting:  77.5478589535
Sprinkler Off
 Arduino:Moisture_Level:  85
Alert Delay Counting:  80.3058040142
Sprinkler Off
 Arduino:Moisture_Level:  85
Alert Delay Counting:  83.0799438953
Sprinkler Off
 Arduino:Moisture_Level:  85
Alert Delay Counting:  85.9529380798
Sprinkler Off
 Arduino:Moisture_Level:  85
Alert Delay Counting:  88.7524840832
Sprinkler Off
 Arduino:Moisture_Level:  85
Alert Delay Counting:  91.6134319305
Sprinkler Off
 Arduino:Moisture_Level:  85
Alert Delay Counting:  94.4824841022
Sprinkler Off
 Arduino:Moisture_Level:  85
Alert Delay Counting:  97.3082709312                     
           #Alert counter continued. No alert is allowed.
Sprinkler Off
 Arduino:Moisture_Level:  86
Alert Delay Counting:  100.086416006
Alert Delay Counting Ended. Waiting to send Alert Again  
           #Alert counter ended. Waiting for alert.
Sprinkler Off
 Arduino:Moisture_Level:  85
Sprinkler Off

```
