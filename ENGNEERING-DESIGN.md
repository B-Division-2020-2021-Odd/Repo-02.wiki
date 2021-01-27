# Engineering Design
## 1. Problem Definition

𝗣𝗥𝗢𝗕𝗟𝗘𝗠 𝗗𝗘𝗙𝗜𝗡𝗜𝗧𝗜𝗢𝗡 𝗣𝗛𝗔𝗦𝗘 𝟭.1;𝗧𝗼 𝗯𝘂𝗶𝗹𝗱 𝗮 𝗮𝘂𝘁𝗼𝗺𝗮𝘁𝗶𝗰 𝘀𝗲𝗺𝗶 𝘀𝗼𝗹𝗶𝗱 𝗱𝗶𝘀𝗽𝗲𝗻𝘀𝗶𝗻𝗴 𝗺𝗮𝗰𝗵𝗶𝗻𝗲 𝘄𝗵𝗶𝗰𝗵 𝗶𝘀 𝗿𝗲𝗹𝗶𝗮𝗯𝗹𝗲, 𝗽𝗼𝗿𝘁𝗮𝗯𝗹𝗲, 𝗵𝘆𝗴𝗶𝗲𝗻𝗶𝗰, 𝘂𝘀𝗲𝗿-𝗳𝗿𝗶𝗲𝗻𝗱𝗹𝘆.
 
##### 𝗤𝗨𝗘𝗦𝗧𝗜𝗢𝗡 𝗔𝗡𝗗 𝗔𝗡𝗦𝗪𝗘𝗥𝗦
------------------------------------------------------------------------------------------------------------
|SL.NO|QUESTION|ANSWER|OBJECTIVE/FUNCTION/CONSTRAINT|
|-----|--------|------|-----------------------------|
|1|What do you want to Dispense| ketchup |objective|
|2|machine should be reliable and hygienic| yes| objective
|3|What is size of product you prefer| portable and compact |objective|
|4|Machine should not be noisy | Okay| objective|  
|5|What is your budget|4500rupees|constraint|
|6|what is the time you expect to provide you the machine| 3 months| constraint|
|7|What quantity of ketchup do u want to store in it | 2litres| constraint|
|8|What quantity of ketchup u want to dispense at once|5ml| constraint|
|9|Blink light while dispensing| yes | function|
|10|Play music when ketchup is at low level |yes |function|
|11|Machine should sense the hand or object| yes |function|
|12|Machine should indicate ON\OFF| yes| function|

𝗣𝗥𝗢𝗕𝗟𝗘𝗠 𝗗𝗘𝗙𝗜𝗡𝗜𝗧𝗜𝗢𝗡 𝗣𝗛𝗔𝗦𝗘 𝟭.2;𝗧𝗼 𝗯𝘂𝗶𝗹𝗱 𝗮 𝗮𝘂𝘁𝗼𝗺𝗮𝘁𝗶𝗰 𝘀𝗲𝗺𝗶 𝘀𝗼𝗹𝗶𝗱 𝗱𝗶𝘀𝗽𝗲𝗻𝘀𝗶𝗻𝗴 𝗺𝗮𝗰𝗵𝗶𝗻𝗲 𝘄𝗵𝗶𝗰𝗵 𝗶𝘀 𝗿𝗲𝗹𝗶𝗮𝗯𝗹𝗲, 𝗽𝗼𝗿𝘁𝗮𝗯𝗹𝗲, 𝗵𝘆𝗴𝗶𝗲𝗻𝗶𝗰, 𝘂𝘀𝗲𝗿-𝗳𝗿𝗶𝗲𝗻𝗱𝗹𝘆.

𝗜𝗗𝗘𝗡𝗧𝗜𝗙𝗬 𝗖𝗟𝗜𝗘𝗡𝗧𝗦 𝗢𝗕𝗝𝗘𝗖𝗧𝗜𝗩𝗘𝗦;
------------------------------------------------------------------------------------------------------------------
*  Machine should be reliable and compact. 
*  Machine should on electricity. 
*  Machine should be portable and hygienic.
*  Machine should dispense ketchup.
*  Machine should not be noisy.
 
𝗣𝗥𝗢𝗕𝗟𝗘𝗠 𝗗𝗘𝗙𝗜𝗡𝗜𝗧𝗜𝗢𝗡 𝗣𝗛𝗔𝗦𝗘 𝟭.3;𝗧𝗼 𝗯𝘂𝗶𝗹𝗱 𝗮 𝗮𝘂𝘁𝗼𝗺𝗮𝘁𝗶𝗰 𝘀𝗲𝗺𝗶 𝘀𝗼𝗹𝗶𝗱 𝗱𝗶𝘀𝗽𝗲𝗻𝘀𝗶𝗻𝗴 𝗺𝗮𝗰𝗵𝗶𝗻𝗲 𝘄𝗵𝗶𝗰𝗵 𝗶𝘀 𝗿𝗲𝗹𝗶𝗮𝗯𝗹𝗲, 𝗽𝗼𝗿𝘁𝗮𝗯𝗹𝗲, 𝗵𝘆𝗴𝗶𝗲𝗻𝗶𝗰, 𝘂𝘀𝗲𝗿-𝗳𝗿𝗶𝗲𝗻𝗱𝗹𝘆.

𝐈𝐃𝐄𝐍𝐓𝐈𝐅𝐘 𝐂𝐋𝐈𝐄𝐍𝐓𝐒 𝐂𝐎𝐍𝐒𝐓𝐑𝐀𝐈𝐍𝐓𝐒;
 ------------------------------------------------------------------------------------------------------------------
* Budget of machine should not exceed 4500Rs.
* Machine should store at least 2liters of ketchup in it.
* Machine should dispense 5ml of ketchup at once when object is sensed.
* Machine should be built in 3 months.

𝗣𝗥𝗢𝗕𝗟𝗘𝗠 𝗗𝗘𝗙𝗜𝗡𝗜𝗧𝗜𝗢𝗡 𝗣𝗛𝗔𝗦𝗘 𝟭.4;𝗧𝗼 𝗯𝘂𝗶𝗹𝗱 𝗮 𝗮𝘂𝘁𝗼𝗺𝗮𝘁𝗶𝗰 𝘀𝗲𝗺𝗶 𝘀𝗼𝗹𝗶𝗱 𝗱𝗶𝘀𝗽𝗲𝗻𝘀𝗶𝗻𝗴 𝗺𝗮𝗰𝗵𝗶𝗻𝗲 𝘄𝗵𝗶𝗰𝗵 𝗶𝘀 𝗿𝗲𝗹𝗶𝗮𝗯𝗹𝗲, 𝗽𝗼𝗿𝘁𝗮𝗯𝗹𝗲, 𝗵𝘆𝗴𝗶𝗲𝗻𝗶𝗰, 𝘂𝘀𝗲𝗿-𝗳𝗿𝗶𝗲𝗻𝗱𝗹𝘆.

𝗜𝗗𝗘𝗡𝗧𝗜𝗙𝗬 𝗖𝗟𝗜𝗘𝗡𝗧𝗦 𝗙𝗨𝗡𝗖𝗧𝗜𝗢𝗡𝗦.
-------------------------------------------------------------------------------------------------------------------
* Machine should sense the object.
* Machine should dispense ketchup.
* Machine should display light while dispensing.
* Machine should indicate when ketchup is low.
