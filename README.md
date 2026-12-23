# GillaFridaTricker
this is, a apk that makes gilla think that Frida is on the VR when it is not on there, you can turn it off and on. i did use ai because i dont know how to code kotlin. lol.        MAKE SURE TO READ THE README!!!!







  requirements: VR, Shisuku, and yea thats it

  How to get shizuku on VR: Download the latest version of shizuku and 11.5 on github,

                           Install the 11.5 ver of shizuku first and pair your headset by downloading lightning launcher on the meta quest store (its free)

                           In Lightning launcher Scroll down until you see the android settings, (it should be a teal background with a gear, and then click it and press open.

  Enable DEV mode and Pair

                          in android settings go down to > About headset, and scroll until you see the build number and tap that a bunch of times, (that should give you developer mode)

                          Then go to system and find "developer options > Wireless debugging, and turn that on then click it to go into its options.

                          Then press "Pair device with pairing code" It should have a large 6 digit pairing code.

                          open shizuku 11.5 and press "start via wireless debugging" and press "pairing" then type the 6 digit pairing code into there.

                          It should exit right out after its paired. Then press "start" (right under the button that says "pairing") then you should see a window with a Code looking stuff (KEEP it OPEN!!) then go to your files and press on the new version of shizuku and install that (or update) while the old version is running. 

                          Then open the new shizuku and press start. (that should start the process) now open the APK That i made (AKA the Gillafridatricker.apk) and it should say stuff about asking if it can use shizuku, select yes for all of them.

Test it out!

                          Now on the apk window press something like enable and if its enabled gilla will think your using frida. 


How it works

                          it works by putting a file named frida-server in /data/local/tmp/ 

                          when you disable it it deletes it.

                          Gilla does this because frida is code injector thing so gilla looks for a file named that, If there is one it shows that error


Notes PLS READ!


                           the file on your headset is going to be called Gilla root toggle because thats what chat decided to name it, LOL

                           Also if it breaks and you cant join Gills anymore Just Go into That same folder and delete Frida server.

                           Also this does not root your headset nor installs frida, (it just creates an empty file named Frida-server.)
