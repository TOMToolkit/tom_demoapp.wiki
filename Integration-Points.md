# Integration Point Basics
Integrating your custom apps into the TOMToolkit may involve taking advantage of specific integration points within the toolkit. These integration points are built-in places where the toolkit will incorporate code from your `custom_code` app to allow users access to your code without you having to overwrite any fundamental TOMToolkit pages.

A typical integration point implementation will require you to add the appropriate method to your `apps.py` as well as some piece of code that will be implemented. The TOMToolkit will check the AppConfig for each installed app, and use the appropriate method to impleme

# Example Integration Points
## URL Paths
### AppConfig Method: `include_url_paths`

### Descirption:
Integration point for adding URL patterns to the Tom Common URL configuration. 
This method should return a list of URL patterns to be included in the main URL configuration.

### How to Use:
We create a [urls.py](https://github.com/TOMToolkit/tom_demoapp/blob/dev/tom_demoapp/urls.py) to contain our urls. We can then include these in our AppConfig by having `include_url_paths` return 
```
urlpatterns = [ path('myapp/', include('my_app.urls', namespace='myapp'))]
```

## Target Detail Buttons
![image](https://github.com/user-attachments/assets/77d3ad21-797f-4e51-ad85-d9c102cc79b6)

## Navbar Items
![image](https://github.com/user-attachments/assets/cbbc063e-bc0a-403d-8bb0-a86cf9e76a73)


## Profile details
![image](https://github.com/user-attachments/assets/cbb694a1-561a-441e-971c-c8cd4bb7745b)



## User Lists
![image](https://github.com/user-attachments/assets/f4bba5a3-d213-4bc6-a170-18d1e53fccee)


