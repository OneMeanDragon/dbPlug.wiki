# Welcome to the DragonBot 7 Plugin wiki!

API Interface
--------------------------------------------------------
```
This function is still being updated. (As of build: 72)

API.ConfigGetValue(std::string file_name, std::string key_search_string, 
                   std::string &string_out, std::string default_value)

1. std::string file_name
     (File and path of the configuration file we want to query. [If this said file does not exist, the 
      function will self create provided file.]

2. std::string key_search_string
     (The key in which we are querying [eg: "PLUGINNAMEHERE_variablewhichwearelookingfor="]

3. std::string &string_out
     (Our return value, the value which follows "key_search_string" within the config)

4. std::string default_value
     (This value can be "", this value is what is placed in the config if we cant find said 
      key, the function will auto create "key_search_string" if it is missing from the config 
      and save "default_value" in the value slot.)
```
