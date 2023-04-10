# ViewCollectives 
ViewCollectives are similar to Django admin pages as in that they represent a standalone section of the site that is constructed automatically. Each ViewCollective is initiated by a registry instance:

_Class_ **ViewCollectiveRegistry**(_collective_namespace, folder_name, config_class=None, root_namespace=None_)  

`collective_namespace`: The url namespace for pages. E.g. 'my_registry' would allow reverse("my_registry:my_page")  
`folder_name`: Folder name in which config files can be found. Automatically searches all registered modules  
`config_class = None`: The type of class that contains config information. Defaults to ViewCollectiveConfig  
`root_namespace = None`: Namespace the registry is located in (if any)



In any module including the one in which the registry is created it now possible to define `Config` classes in the `configs.py` file. Each of the config files is represented by a unique subsection on the page. Some of these configs can be disabled depending on pre-defined criteria through the `check_access_validity()` method.

## Config classes
Config classes contain the several pages available within config as well as regulates access.

### Creating a config class
Whenever you want to create a config class for a specific registry, create a config class in the `configs.py` file placed in a folder with the _folder_name_ defined when instantiating the registry instance.

```
from django.urls import path
from utils.viewcollectives import ViewCollectiveConfig

class ExampleConfig(ViewCollectiveConfig):
    name = "Example Configuration"
    icon_class = ''
    url_name = "example_home"
    url_keyword = "some/url/path"

    def get_urls(self):
        """ Builds a list of urls """
        return [
            path('', views.ExampleHome.as_view(config=self), name='example_home'),
        ]
```
In the example above, the config automatically redirects to the ExampleHome page found at the url `...some/url/path/`.
When implementing your own views for the config make sure that it implements the `ViewCollectiveViewMixin` class and that the `as_view` method sets the config class. Otherwise the program will error out (a view should be aware of the config class it is part of).

There are also a couple of other values possible to set:

*order_value*  
A value that determines the ordering compared to other configs present

*namespace*
Places all urls in a seperate namespace. I.e. reversing a url would consist require `registry_namespace:config_namespace:path_name` in order to retrieve the url.  
Note: This does not automatically adjust _url_name_ in the config file. For safety you need to place the namespace in the _url_name_

### Limiting access
It is possible to limit access to a config. By default it is possible to limit access by selecting the following attributes:

*requires_login* (_default=True_): whether the user needs to be logged in  
*requires_membership* (_default=True_): whether the user needs to have a membership connected (including old members) 

It is also possible to extend the `check_access_validity()` method.
```
class ExampleConfig(ViewCollectiveConfig):
(...)
def check_access_validity(self, request):
        if not super(ViewCollectiveConfig, self).check_access_validity(request):
            return False
        # Add your logic here
        return True
```
The `check_access_validity()` method is triggered by the `ViewCollectiveViewMixin`. If there are any parameters in the View class you used you want to use for this check,  you can extend the `_get_other_check_kwargs()` method in your View. This method should return a dictionary of attributes that are fed to the `check_access_validity()` method. Do note that `check_access_validity()` for this config is triggered by views in other configs in the registry. So make sure the logic is applied in all configs (i.e. make all your views inherit a custom extention class of `ViewCollectiveViewMixin`)


# Collectives in Squire
Squire uses two collectives. One to render account related pages (registry defined in the user_interaction module) and one to allow for the association_group pages (registry defined in the committees module)

## Account collective
> namespace: "account"  
> folder_name: "account_pages"  
> config_class: user_interaction.accountcollective.AccountBaseConfig  
> view_class: user_interaction.accountcollective.AccountViewMixin  

Contains several configurations to control the users account. These include member related data, a page containing all groups the member is in. An inventory page and more. Some of these pages may be disabled for non-members


## AssociationGroup collective
> namespace: "committees"  
> folder_name: "committee_pages  
> config_class: committees.committeecollective.CommitteeBaseConfig  
> view_class: user_interaction.accountcollective.AccountViewMixin  

The Associationgroup Config panels are made for members of that group to control certain aspects related to their group. As such it automatically detects whether a user is part of that group and whether that group has access to the specific config. To control whether the panel is active use the `group_requires_permission` property in the config.

In the View class, retrieve the group can be retrieved through `self.association_group` or `{{ association_group }}` in the template

Make sure that all templates using this collective contain the following:
```
{% extends 'committees/group_detail_base.html' %}
{# Load whatever templatetags you need #}

{% block content %}
  {{ block.super }}
  <! -- Add your content here -->
{% endblock %}

```
