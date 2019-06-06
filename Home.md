## 0. Background

Stroke is very dangerous disease. If you get a stroke, it's very likely to become hemiplegic and it will be very difficult to live a normal life again. So the patient should do exercise everyday to rehabilitate. But choice of rehabilitation contents is very narrow and repeatable so patients easily loose interest. 

So we thought of a rahab game that is very fun so that patients won't get tired of doing activity everyday.

## 1. Overview

This project is VR based rehabilitation game for stroke patients along with wearable device. Main goal is to motivate patients so that they can continue to rehabilitate. Game shows score history and change difficulty with those results. With this game, patients will self-motivate to play everyday. 

The functions provided are as follows.

## 2. Key contents
#### MYO band
> We used MYO band to sense user's behavior. It is wearable band that consists of 8 EMG sensors, 1 gyro and 1 accelerator. EMG sensor detect muscles' electrical signal and sense movement. 

#### Data analysis
> We analyzed data from MYO band to check various movement of users using tensorflow. Game shows 
achievement data of each game so that patient can know their active range and response time.

#### Game
> We made game out of unity3D. Player should get rid of moving obstacles with 2 command. The farther player hit the object, the more they get as score. Player don't have to move and stand still to play this game.

## 3. How to build this project on your device
First, you need MYO band. It is no longer available on the internet nor off-line. But you can get MYO sdk from [here](https://support.getmyo.com/hc/en-us/articles/360018409792-Myo-Connect-SDK-and-firmware-downloads).

Connect SDK to unity and you are all set to use this application.

Download this code on your desktop and import to unity project. Now you are ready to use our project.