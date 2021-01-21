# Lessons Overview

1. Define what this Remote Sensors Project is all about.
2. Explain why anyone would want to own a Remote Sensor.
3. Define how this project is built, with code and links to all hardware.

## Remote Sensors Project
Remote Sensors are electronic sensing devices, ranging from Temperature, Humidity, Water Levels, Baremetic Pressure, Gas, Smoke, Fire, Magnetical for GPS for a compass, and the list goes on, and many reasons why you would want one, so you have to buy one or build one, and I will show you how to do both, so first we have to define what this Project is, and it is about using a specific product line made to work together for industrial applications, so this equipment would have to be certified, and that cost money, so we will skip that step, but acknowledge it should be done, so I will cover how to verify, test, and certify this election equipment.

The project consists of a Computer and a Remote Sensor box that is connected over a PoE cable and Wireless at the same time, this is redundancy and not an either-or situation, the PoE charges the batteries, so it is required, the Wireless is to notify your power went down, and to keep working till you get it back up.

## Why Buy?
This is a great question, I will make my web page public, so you do not have to, but it only records my location, and not much good for yours, so buying is really your only option, share with the city will work, I can do that, but the more points or machines that are networked together by creating a public domain anyone can point to and electronically join, so it can pinpoint all the fluctuations around the world, so this can be a community project, no reason to have one in every house, so I would look into a community project.

## How to
How to is the boring part for most and the most exciting for geeks like me, so let me geek you out, we will start with the Computer, we can use Pi 4 with 4 GB Ram, the 8 GB ones are not Manufactured yet to the best of my knowledge, but I will ask about the availability in the future and update this, so the other option is Nvidia and I cannot wait to start that part of this Project, do not get me wrong, Pi 4 with 4 GB and a 32 eMMC Flashcard is all you need, it is cool, as in not hot to the touch, slang, it is Witchcraft, words with more than one meaning, when did Hot become good in Electronics, and cool become good for a heater, so I will try to be clear about all my details so there is less confusion as if that is possible in Electrionics when it comes to building Remote Sensor Packs, that can locatated up to the rate distance for the cable you are using, and the PoE specifications, so a roll with a thousand feet in it is no problem, just add routers/switches that repackage the signals in between them to extend them, most do nowadays, but not in some equipment, so make sure it does, PoE and Internet CAT 4, 5, 6 and beyond all have limited, we are charging batteries at the other end, so you need a PoE routher/switch and not a regular one, the Power cables are what is different about them, and what makes this limit something we must not only understand and respect when it comes to deploying any project like, it must be tested at various lengths to insure it is safe.

I will make one video that shows you the math behind PoE cable lengths and restrictions, so this will not be left as a side note, but as a very detailed breakdown of all the physics, math, and actual testing with meters, if I can afford to buy any that is, otherwise, it is just a 30-year-old voltmeter, so everyone should have one of these, you can buy newer ones, so do not go out looking for vintage ones, I just turned 60, and showing my age with my equipment, but really it is all you need, that and the math.

My concept is to build all this stuff, and not just show images I downloaded from their site, just copying and pasting in all their code, well actually that is what we will do, only I wanted to make sure you know how, so let us get started with that subject, the Wiki.

I will cover the Computer in two separate pages, one for the Pi and one for the Nvidia, so this does not get confusing, the two are nothing alike in some ways, and it is those differences we pay for in terms of cost and power, pushing PoE to a shorter limit, and sometimes just not doable and you need to run a charging cable to it, so we must balance this circuit so the wires can handle the load, and using your fingers to feel the wire is not a good idea to rely on, but if it is warm, you may want to meter it.

The Wiki for the Cellular SIM-7500G-H is here https://www.waveshare.com/wiki/SIM7600G-H_4G_HAT

![sim7600g-h](https://github.com/Light-Wizzard/Remote-Sensors/blob/main/images/sim7600g-h-4g-hat-7_4.jpeg)

This is our gateway to the Internet, Email, SMS, Voice, and more, plus with have a dedicated Internet cable using the PoE cable, which also gives us Power over the internet cable.


## Pi versus Nvidia
You need a reason to want to use Nvidia over Pi, those reasons are simple, speed and AI software, they both will do a job, so we must look at what jobs would require an Nvidia, and they are only limited to our Imagination, but let us talk about what uses less power, and still gets the job done in time, so in short, Nvidia is when you need it, and Pi is for when you do not, and for our Sensors, we do not, so I will come up with a Sensor pack that will, it will use Nvidia to catalog and track all objects in its view and record them, and I can do this on the Pi but will show you hardware really does matter, and you will not want to go back to Pi, but the first program you write, you will love the days of Pi.

## Programming Languages
I will only use C, C++, and Javascript that looks like C, so if you know Javascript or Java, C or C++ is not a problem and for the most part work the other way around as well, since they are all based on C, and I will only use Qt QML, C++, and Javascript.

There is programming done on the MCU / Arm boards https://www.waveshare.com/product/mcu-tools/core-boards-compact-boards/stm32-core.htm and I am starting to sound like a Waveshare sponsor, but they really do have the best products that work together in an industrial application, so I am going to share this knowledge with you, so you can build your own Remote Sensor, so keep in mind all these platforms have their own language, most use Javascript or C structure, but not all.

## Animation
I like to use [Blender](https://github.com/blender) and [Unreal-Engine](https://github.com/Light-Wizzard/UnrealEngine) to make animations, and [KiCad](https://github.com/KiCad) for Electronic Schematics, so I will teach all 3.

I will use Blender where it shines and do the same for Unreal-Engine and KiCad, and publish all the files at this repository, so you can download the models, and know how to use them to convert for your own project.

## Licenses
I am unlicensed, you can add any you like, that is what unlicensed means, it is a lack of any being applied to it to begin with, that makes them different.

All images and documentation I get are from Waveshare and their licenses apply to all their stuff, I have no affiliation with them other than as a loyal customer and only known to them as asking too many questions.

## Work in Progress
This is a work in progress, I have parts in my shopping cart, and have plans to buy them, then the fun begins, I have something to work on, and a case will be the first thing, and like a sells pitch, Waveshare has many cases, so I will not be building any, and only buying off the shelf stuff that just works out of the box, that is what we all hope, but life is not always that easy, so I will go over how to troubleshoot stuff that goes wrong.


