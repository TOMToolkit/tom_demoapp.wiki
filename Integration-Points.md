# Integration Point Basics
Integrating your custom apps into the TOMToolkit may involve taking advantage of specific integration points within the toolkit. These integration points are built-in places where the toolkit will incorporate code from your `custom_code` app to allow users access to your code without you having to overwrite any fundamental TOMToolkit pages.

A typical integration point implementation will require you to add the appropriate method to your `apps.py` as well as some piece of code that will be implemented. The TOMToolkit will check the AppConfig for each installed app, and use the appropriate method to impleme

# Example Integration Points


## URL Paths
### AppConfig Method: `include_url_paths`

### Description:
Integration point for adding URL patterns to the Tom Common URL configuration. 

This method should return a list of URL patterns to be included in the main URL configuration.

### How to Use:
We create a [urls.py](https://github.com/TOMToolkit/tom_demoapp/blob/dev/tom_demoapp/urls.py) to contain our urls. We can then include these in our AppConfig by having `include_url_paths` return 
```
urlpatterns = [ path('myapp/', include('my_app.urls', namespace='myapp'))]
```

## Target Detail Buttons
### AppConfig Method: `target_detail_buttons`
### Description:
Integration point for adding buttons to the target detail view.

This method should return a list of dictionaries, each containing the keys:
This method should return a list of dictionaries that include a `partial` key pointing to the html template to be included under the Target Name. These are typically buttons or links relating to actions for that specific target.  An optional `context` key may be included that should point to the dot separated string path to the templatetag that will return a dictionary containing new context for the accompanying partial.

Including this integration point will add a button immediately under the target name on the Target Detail page.

![image](https://github.com/user-attachments/assets/77d3ad21-797f-4e51-ad85-d9c102cc79b6)
### How to Use:
The [partial](https://github.com/TOMToolkit/tom_demoapp/blob/f49c3ae2cdfe1ae2f55042e50b731215f5757d3f/tom_demoapp/templates/tom_demoapp/partials/demo_button.html) and context described above will be used to create a button.
The `class` element value in the partial can refer to the bootstrap custom style class for [Buttons](https://getbootstrap.com/docs/4.0/components/buttons/).


## Target Detail Tabs
### AppConfig Method: `target_detail_tabs`
### Description:
Integration point for adding tabs to the Target Detail Page.

This method should return a list of dictionaries that include a `partial` key pointing to the html templates to be displayed as a tab. The `label` key should be the string to be displayed on the tab itself. If there is any context for the partial, it should be included as a dot-separated path to the context method.

<img width="888" height="279" alt="tom_target_tab" src="https://github.com/user-attachments/assets/c3280fd4-49ec-45f0-a17c-61ae82a454ee" />

### How to Use:
A partial is needed that represents the actual html to be displayed in the tab. The path to this partial is included as the partial element in the dictionaries returned by the `target_detail_tabs` method. 


## Navbar Items
### AppConfig Method: `nav_items`
### Description:
Integration point for adding items to the navbar.

This method should return a list of dictionaries that include a `partial` key pointing to the html templates to be included in the navbar. An optional `context` key may be included that should point to the dot separated string path to the templatetag that will return a dictionary containing new context for the accompanying partial. The `position` key, if included, should be either "left" or "right" to specify which side of the navbar the partial should be included on. If not included, a left side nav item is assumed.

![image](https://github.com/user-attachments/assets/cbbc063e-bc0a-403d-8bb0-a86cf9e76a73)
### How to Use:
A [partial](https://github.com/TOMToolkit/tom_demoapp/blob/dev/tom_demoapp/templates/tom_demoapp/partials/navbar_list_demo.html) is needed that represents the actual html (typically a list of links) to be placed into the Nav bar. The path to this partial is included as the partial element in the dictionaries returned by the `nav_items` method.


## Profile Details
### AppConfig Method: `profile_details`
### Description:
Integration point for adding items to the user profile page. Profile items will be added in two columns, split as evenly as possible by number of items.

This method should return a list of dictionaries that include a `partial` key pointing to the path of the html profile partial. The `context` key should point to the dot separated string path to the templatetag that will return a dictionary containing new context for the accompanying partial. Typically, this partial will be a bootstrap card displaying some app specific user data.

![image](https://github.com/user-attachments/assets/cbb694a1-561a-441e-971c-c8cd4bb7745b)
### How to Use:
Both an html [partial](https://github.com/TOMToolkit/tom_demoapp/blob/dev/tom_demoapp/templates/tom_demoapp/partials/profile_demo.html) and [method](https://github.com/TOMToolkit/tom_demoapp/blob/44a0fad223a615f11a9d8a180a171dc686092f03/tom_demoapp/templatetags/demo_extras.py#L11) returning context for the partial must be included. 


## User Lists
### AppConfig Method: `user_lists`
### Description:
Integration point for adding items to the user list page.

This method should return a list of dictionaries that include a `partial` key pointing to the path of the html user_list partial. The `context` key should point to the dot separated string path to the templatetag that will return a dictionary containing new context for the accompanying partial. 

Typically, this partial will be a bootstrap table displaying some app specific user list or similar.

![image](https://github.com/user-attachments/assets/f4bba5a3-d213-4bc6-a170-18d1e53fccee)
### How to Use:
Both an html [partial](https://github.com/TOMToolkit/tom_demoapp/blob/dev/tom_demoapp/templates/tom_demoapp/partials/demo_user_list.html) and [method](https://github.com/TOMToolkit/tom_demoapp/blob/44a0fad223a615f11a9d8a180a171dc686092f03/tom_demoapp/templatetags/demo_extras.py#L33) returning context for the partial must be included. 

## Data Services
### AppConfig Method: `data_services`
### Description:
Integration point for adding dataservices to the nav bar drop down and "Catalog Search" menu on the Targets Page.

This method should return a list of dictionaries that include a `class` key pointing to the dot separated path of the `DataService` class.  

Typically, this class will be an extension of the `tom_dataservices.dataservices.DataService'.

<img width="1302" height="440" alt="image" src="https://github.com/user-attachments/assets/3a34004f-1e13-4c14-b889-267630483cfa" />
<img width="1302" height="440" alt="image" src="https://github.com/user-attachments/assets/21b017fc-1efd-4489-a487-d2992d22d9ed" />

### How to Use:
A [DataService](https://tom-toolkit.readthedocs.io/en/stable/data_services/create_dataservice.html) is required.

## Observation Facilities
### AppConfig Method: `observation_facilities`
### Description:
Integration point for including observation facilities in the TOM.

This method should return a list of dictionaries, one per facility your app provides:
- `class` (required): dot separated path to a Facility class (an extension of `BaseRoboticObservationFacility` or `BaseManualObservationFacility`).
- `url` (optional): the namespaced URL name of the facility's index page. When present, the facility appears as a menu item in the navbar **Facilities** dropdown, linking to that page. Omit `url` for a facility with no index page: it is still fully registered (observe buttons on the Target Detail page, observation forms) but gets no navbar menu item. If no installed app supplies a `url`, the Facilities dropdown is not displayed at all.

Facilities from this integration point are combined with `settings.TOM_FACILITY_CLASSES` by `tom_observations.facility.get_service_classes()`, so a TOM only needs to add your app to `INSTALLED_APPS` — no settings changes are required. A facility appearing in both sources (same facility `name`) is registered once.

### How to Use:
[demo_facility.py](https://github.com/TOMToolkit/tom_demoapp/blob/dev/tom_demoapp/demo_facility.py) shows a minimal Facility class (and its observation Form), and [apps.py](https://github.com/TOMToolkit/tom_demoapp/blob/dev/tom_demoapp/apps.py) the AppConfig method. The facility index page is an ordinary view in your app's [urls.py](https://github.com/TOMToolkit/tom_demoapp/blob/dev/tom_demoapp/urls.py) — note that the `url` value must include your app's URL namespace (whatever `include_url_paths` used as `namespace`):

```python
def observation_facilities(self):
    return [{'class': f'{self.name}.demo_facility.DemoFacility',
             'url': f'{self.short_name}:facility-index'}]
```

For real-world implementations of this integration point, see [tom_cfht](https://github.com/TOMToolkit/tom_cfht).
