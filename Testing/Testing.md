Test 1 – Load Cell and HX711 Calibration

Objective: Verify that the load cell could accurately measure the weight of the water bowl.

Procedure: Connected the load cell to the HX711 amplifier and ESP32. Uploaded a test sketch to Arduino IDE to read and print weight measurements.

Results: Initial readings weren't changing despite changing weight on load cell.

Solution: Investigate wiring by utilizing multimeter to find improper connections. Was able to find A- connection wasn't properly soldered to HX711.
          
Status: Complete

Test 2 - MOSFET switch

Objective: Verify the MOSFET switches the output on to power water pump when prompted from ESP32

Procedure: Connected the load cell, HX711, and MOSFET to ESP32 while supplying power to the MOSFET and having the output power the water pump. Ran code from Arduino IDE to switch MOSFET on when load cell reaches threshold weight.

Results: When load cell reached set weight, MOSFET turned on, but didn't power water pump. 

Solution: Investigate wiring for output and input power. Was able to find that 5V power supply was defective and wasn't supplying enough voltage. Changed power supply and worked after that.
          
Status: Complete

Test 3 - Cable Gland Water Ingress Test

Objective: Check if water leaks through or not from water resevoir to electronics box 

Procedure: Have the two cable glands (for water pump power cable and water pipe) installed with the cable gland tightened in holes of water resevoir. Then, fill the water resevoir with water and test on electronics side whether water leaks through or not.

Results: When water was poured in the resevoir, both cable glands started dripping water into the electronics box, due to the water pressure on the gland and incomplete coverage of hole between the two sides.

Solution: 3D print washers for the cable gland to fill in the missing contact points and block the water from seeping into the electronics box. 
          
Status: Complete

<img width="3024" height="4032" alt="Cable Gland 3D Printed Washers" src="https://github.com/user-attachments/assets/6d630b07-5bdd-41ac-9953-6304ea8e25fe" />
<img width="4284" height="5712" alt="Cable Gland Setup" src="https://github.com/user-attachments/assets/85dcd532-0427-468d-acff-a9a147d14cb0" />


Test 4 - Integration of removable Water bowl with Main Structure

Objective: test the water bowl base integrity on the load cell and make sure it doesn't tip over when on the load cell while developing a way to have the water bowl removable to clean it out when necessary

Procedure: Install magnets on both the load cell and bottom of water bowl to allow the bowl to be removable and test whether it will hold when filled with water.

Results: When I filled the bowl up with water, the bowl tipped to one side due to uneven filling of water when water was pumped up.

Solution: Have a bigger surface area between the water bowl and load cell to spread out the weight of the bowl and prevent it from tipping over on any side. As a quick solution, I used a breadboard as the surface between the load cell and water bowl and used the underside of the breadboard as a magnet to the water bowl. By doing this, I was able to fill up the water bowl succesfully while keeping it stable.

Status: Complete

Test 5 - Complete Test of First Prototype

Objective: make sure the system integrates successfully together before finishing up first prototype

Procedure: Check everything out with the electronics, water pump system, coding, and structural integrity of design. 

Results: When I turned on the system, I was met with one flaw with the water system of the where when it shut off, the back drained back into the water reservoir due to gravity pushing it back down from the bowl because the bowl was placed higher than the pump.

Solution: Install a one-way check valve to ensure water doesn't back drain into the water reservoir and to keep the water in the bowl.

Status: In Progress

<img width="1110" height="1110" alt="image" src="https://github.com/user-attachments/assets/7cfa8487-c6bd-49e3-8be1-589bb179b6bf" />






