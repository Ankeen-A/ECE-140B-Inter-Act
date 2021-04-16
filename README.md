# ECE140B TEAM PROJECT
## RUFF RIDERS <Inter-Act Live>

### Team Members
- **Seok Jun Park**
    - PID: A15745118
    - Email: sjp002@ucsd.edu
    - Personal Profile: https://www.instagram.com/o0ojunny/
- **Kimberly Johnson**
    - PID: A16046941
    - Email: krj003@ucsd.edu
    - Personal Profile: ???
- **Ankeen Arestakesyan**
    - PID: A16576570
    - Email: aarestakesyan@ucsd.edu
    - Personal Profile: ???
- **Christian Bissett**
    - PID: A15345034
    - Email: cbissett@ucsd.edu
    - Personal Profile: ???

### GOAL
1. Make a physical device that the public can interact with via donations or votes.
2. blah blah
3. blah blah

### Challenges & Features
1. Challenges
    - Get a Domain
    - Make Websites (Frontend, Backend)
    - Have Arduino read from internet when to trigger
    - Make toys to interact with
2. Key Features
    - Immediate donation option
    - Donation goal option
    - Voting option
    
### Main Domain
Access to: https://compassionate-euclid-3a3fbd.netlify.app/

Current Tasks to do: Setting up website on heroku or google apps hosting

### FRONTEND
- **Splash Page**
  - Make something like an advertisement for the product has to link to a user dashboard
    and a public interface dashboard
- **Device Owner Dashboard**
- **Public Interface Dashboard**
- **User Dashboard**
  - Selecting which mode of triggering
  - Setting the price for a trigger
  - Setting a goal for a trigger
  - Manual trigger for testing
    
### BACKEND
**Required REQUESTS**
- **POST**: From owner trigger mode
- **POST**: From owner price for trigger
- **POST**: From owner goal for trigger
- **POST**: From owner manual trigger
- **POST**: From public donate
- **GET**: From Arduino should it trigger
- **GET**: From public price of donation
- **GET**: From public price goal
- **GET**: From public current level of price goal

### Making TOYS
Each of us comes up with a toy we want to have running during our presentation. Ideally,
it's a simple ON/OFF 5V Triggerable Item that we can 3D Print and would be easier 
to make a circuit for.

### Interfacing with Arduino
Get an Arduino to regularly make **GET** requests to a website and light an LED.

**Things to Have**
- Arduino
- WIFI Adaptor
- TOYS

**Useful Links**: To be updated
- **Arduino HTTP Request**: https://arduinogetstarted.com/tutorials/arduino-http-request
- **WIFI Sensor Tutorial**: https://www.youtube.com/watch?v=qU76yWHeQuw
- **Write POST to Server**: https://youtu.be/32VcKyI0dio
- **Eli Computer Guy**: https://www.elithecomputerguy.com/2019/07/write-post-data-to-server-with-arduino-uno-with-wifi/