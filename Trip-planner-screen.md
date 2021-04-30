# Introduction
In this part of application users can plan their trip. While planning users choose destination country from list, city, link or address to accommodation, date of departure and other important information.

# Main features
When users click on link "Add a new plan" in navigation drawer, it redirects them to main interface for planning a trip. It consists of list of all information that they have to choose before saving the trip. Interface is shown in picture below. 

SLIKA


All parts of the trip planning are constructed in the same way. Firstly, for every part of the list, user can click on button, for example "Add country", it redirects them to fragment responsible for that part of planning. After users choose that part of information, they can click on button "Next" if they want to confirm that or "Cancel" if they don't. After clicking "Next", the application redirects them to next fragment of planning, but after clicking "Cancel" it redirects them back to the main interface shown on the image above. 
In main interface, if users have already chosen some information, that information is diplayed, or if not, there is a default sentence displayed, for example "neka rečenica". Example for choosing a country is shown in the images below.

SLIKA

## Choosing destination country
For this part of trip planning an Android Country Picker library was implemented from this link https://github.com/hbb20/AndroidCountryPicker.
To add this library to the project the following dependencie needs to be added: implementation 'com.hbb20:AndroidCountryPicker._version_'.
To implement country picker in XML layout of country fragment this code was used:

> ```xml
> <com.hbb20.CountryPickerView
>   android:id="@+id/countryPicker"
>   android:layout_width="wrap_content"
>   android:layout_height="wrap_content" />
> ```

And in the java code the country picker was implemented through following functions:

> ```java
> CountryPickerView country = view.findViewById(R.id.country_picker);
> String destination_country = country.getCpViewHelper().getSelectedCountry().getValue().component3();
> ```

Mentioned component3 extracts only the name of the picked country which is sent as an argument to the next fragment "City Fragment" where users can choose a city based on the country they picked in this screen.

### Problems
During implementation of this library Android Studio was constantly showing the NullPointerException error conserning the problem if a country is not picked. This error was resolved in issue [#46](https://github.com/ivancrg/vis.it/issues/46) when the code which gets the destination coutry was surrounded with a condition. This is the condition that needed to be checked: 

> ```java
> country.getCpViewHelper().getSelectedCountry().getValue() != null
> ```

Another problem in this part of the trip planning was sending the information from country fragment to city fragment through the button "Next", and sending information from country fragment to trip planning fragment and than to city fragment through button "Cancel". 
Following code gets the information from drop down list and saves it into bundle arguments to transfer that to the fragment needed.

> ```java
> Bundle args = new Bundle();
> args.putString("key", destination_country);
> CityFragment fragmentCity = new CityFragment();
> fragmentCity.setArguments(args);
>
> FragmentTransaction fragmentTransaction = getActivity()
>      .getSupportFragmentManager().beginTransaction();
> fragmentTransaction.replace(R.id.fragment_container, fragmentCity);
> fragmentTransaction.commit();
> ```

# Issues
[#15](https://github.com/ivancrg/vis.it/issues/15) 
[#17](https://github.com/ivancrg/vis.it/issues/17)
[#18](https://github.com/ivancrg/vis.it/issues/18)
[#44](https://github.com/ivancrg/vis.it/issues/44)
[#45](https://github.com/ivancrg/vis.it/issues/45)
[#46](https://github.com/ivancrg/vis.it/issues/46)
[#47](https://github.com/ivancrg/vis.it/issues/47)
[#48](https://github.com/ivancrg/vis.it/issues/48)

# Tasks and assignees
* Main interface and post request - Ivana Štimac
* Interfaces for specific parts of planning - Hana Rut Lerga