## How to use DAL [c++]

```
int main(){
        dal::Backend::Config config;
        config.app_id = "";
        config.app_key = "";
        config.baudrate = "";
        config.device = "";
        
        dal::DAL::init(config);

        auto dal = dal::DAL::get();

}

```