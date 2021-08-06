# e. Motor sizing and Battery Sizing of the system.

# Motor sizing

Our bot is around 3.5 kg.
Wheels are made of plastic and the coefficient of friction of the floor is around 0.5 or 0.6.
Therefore,   **F=µW**
 

              =.6*3.5
             


            =1.75 N


Wheel diameter[D]=11.5 cm


     Torque= F*D/2
     

     T=1.75 x 5.75
     

 
     =10.06 Kgcm



Total Torque= T x FOS
           


           =10.06 x 1.5
            


          =15.09 kgcm




Therefore, the Total torque is 15.09kgcm.




We have four geared motors for driving so dividing the total torque by 4.



             =15.09/4



             =3.77 Kgcm


Therefore, We need a 3.77kgcm motor which is equivalent to a 30rpm motor of 12V.




# Battery sizing

 We require 4 DC geared motors for our bot so                                                                                                                                                                                                  



 4*300mA = 1200mA @12v




There will be other parts like motor driver IC's L293D sensors like MPU6050 and Arduino board itself which will consume some more amount of current.




Because of which it is better to take into consideration a Factor of safety(FOS) of 1.2




Hence after considering FOS 




1200mA*1.2 @12V = 1440mA @12V





Required mAh = number of hours*capacity





Since we need the bot to work at least 2 hours. 



So required mAh = 2*1440 = 2880mAh.





**Therefore we require around 3000 mAh, 12v battery to run our bot for 2 hours.**



