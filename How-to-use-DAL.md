## How to use DAL [c++]

```
int main(){
    DAL *djiManager_ = nullptr;
    dal::HAL::Config bc;
    bc.app_id = id;
    bc.app_key = key;
    bc.useAdvancedSensing = false;
    bc.device = port;
    bc.baudrate = baudrate;

    std::map<DJI::OSDK::Telemetry::TopicName, int> topics;
    bc.topics = topics; 
    
    // Init
    djiManager_ = dal::DAL::create(bc);

    // Get Mode
    std::string mode;
    djiManager_->telemetry()->getDisplayMode(mode);    

    // Take off
    djiManager_->control()->takeOff(1);
    
    // Added velocity in axis Z
    djiManager_->control()->velocity(0.0, 0.0, 1.0, 0.0);
    
    // Stop
    djiManager_->control()->emergencyBrake();

    // Land
    djiManager_->control()->land();

    // Close
    dal::DAL::close();

    return 0;
}

```
## How to use DAL [python]

```
import dalpy
if __name__ == "__main__":
   # Init
   dji = dalpy.PAL(id, key, port, log)
   
   # Get Status
   status = dji.telStatus()    

   # Take off
   dji.takeoff()
    
   # Added velocity in axis Z
   dji.velocity(0.0, 0.0, 1.0, 0.0)
    
   # Stop
   dji.emergencyBrake()

   # Land
   dji.land()

   # Close
   del dji


```