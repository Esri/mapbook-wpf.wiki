**[this is a draft wiki page that is still in progress...]**

# Offline Mapbook

Create [mobile map packages](http://pro.arcgis.com/en/pro-app/help/sharing/overview/mobile-map-package.htm) with [ArcGIS Pro](http://pro.arcgis.com/en/pro-app/help/sharing/overview/mobile-map-package.htm#ESRI_SECTION1_1E51ECF0BC1741DAA3EB6F9FF671FA35) and use your maps offline using the [ArcGIS Runtime SDKs](https://developers.arcgis.com/arcgis-runtime/)!

## Description 

Learn how to create and share mobile map packages so that you can take your organization's maps offline and view them in the field with an a WPF tablet application.  This example demonstrates how to:
 - Create and share a mobile map package
 - Download the mobile map package from an organization using authenticated access
 - Display a table of contents (TOC) and legend
 - Identify multiple features and display popup data within a side panel
 - Use locators to Search
 - Show bookmarks

## Data Preparation

Here we describe the steps for authoring and packaging the mobile map package used by the WPF app. This work was performed using ArcGIS Pro 1.4.1.

### Data scenario
In this example, an employee of the fictitious 'Naperville Water Company' requires offline access to the following types of data while out in the field:

- An 811 map displaying locations of water mains and lines that should be marked when citizens call '811'
- An emergency response map displaying locations of water valves and their associated mains that might need to be turned off in the case of an emergency leak
- A capital improvement project (CIP) map displaying locations of newly-proposed water mains and water lines that need to either be further assessed or established

The table below summarizes the layers within each map that are visible by default:

| Layer                   | 811 Map | Emergency Response Map | CIP Map |
|:------------------------|:-------:|:----------------------:|:-------:|
| **Water Lateral Lines** | X       |                        | X       |
| **Water Mains**         | X       | X                      | X       |
| **Water System Valves** |         | X                      |         |
| **Reference Backdrop**  | X       | X                      | X       |

### Authoring the data for viewing

#### Setting symbology
It was important that each map be made to look unique and effectively convey its purpose. In order to achieve this, field attributes were chosen that were most relevant to the map's intended goal and then symbolized using a unique value renderer. In many cases, this yielded multiple classes being represented per layer. The following table identifies the attribute chosen for each layer on a per-map basis.

| Layer                   | 811 Map       | Emergency Response Map | CIP Map         |
|:------------------------|:-------------:|:----------------------:|:---------------:|
| **Water Lateral Lines** | pipe material |                        | proposal status |
| **Water Mains**         | pipe material | pipe diameter          | proposal status |
| **Water System Valves** |               | valve type             |                 |

#### Creating a reference backdrop
To keep the mobile map package (.mmpk) as small as possible, the reference layer was packaged into a .vtpk or [vector tile package](http://pro.arcgis.com/en/pro-app/help/sharing/overview/vector-tile-package.htm) and used as basemap within each map. For more information about how to create a vector tile package, see the help topic for the [Create Vector Tile Package](http://pro.arcgis.com/en/pro-app/tool-reference/data-management/create-vector-tile-package.htm) geoprocessing tool.

#### Creating locators
The Offline Mapbook app supports geocoding and search so a [locator](http://desktop.arcgis.com/en/arcmap/10.3/guide-books/geocoding/essential-geocoding-vocabulary.htm) was built for each layer in the app by using the [Create Address Locator](http://pro.arcgis.com/en/pro-app/tool-reference/geocoding/create-address-locator.htm) geoprocessing tool once per layer. Most crucial to this part of the workflow was that 'General - Single Field' was chosen for the "Address Locator Style". This style is useful for allowing searching of the contents within a single field, which was sufficient for the purpose of app.

The following layers in the app are searchable:
- Water Lateral Lines
- Water Mains
- Water System Valves
- Address Points 

Once individual address locators, or .loc files, are created for each layer, the it [Create Composite Address Locator](http://pro.arcgis.com/en/pro-app/tool-reference/geocoding/create-composite-address-locator.htm) geoprocessing tool is ran to combine the locators into one Composite Locator. Worth noting is that a composite address locator does not store the address indexing information as would a standalone .loc file, but rather references the data from the input locators that are specified when it's generated. This composite locator (.loc) file is later specified when building the mobile map package.

#### Setting bookmarks
The Offline Mapbook app supports viewing of predefined, bookmarked locations. [Bookmarks](http://pro.arcgis.com/en/pro-app/help/mapping/navigation/bookmarks.htm) were set in ArcGIS Pro for each map and are included in the mobile map package. When a given map is opened in the app, clicking the 'Bookmark' icon in the upper right corner will open a side pane which presents a list of all bookmarks saved within that map. Clicking a bookmark will zoom to its extent. To highlight this capability, two bookmarks were saved for each of the three maps. 

#### Metadata and thumbnails
Before finalizing the maps for publishing, metadata was created for each map. The Title and Summary properties for each map are accessed in ArcGIS Pro by opening the Map Properties window, double clicking the map title from the Contents pane, and clicking the Metadata tab within. Like the map title and summary, a map thumbnail can also provide context. The thumbnail image for a map can be generated in ArcGIS Pro by right clicking a map's title in the Contents pane and selecting 'Create Thumbnail' from the context menu that appears. The created thumbnail can be viewed by hovering the mouse cursor over the map from the Project pane under the 'Maps' section.

### Packaging for consumption
In order for this data to be consumed within the Mapbook app, it had to first be published as an .mmpk or ([mobile map package](http://pro.arcgis.com/en/pro-app/help/sharing/overview/mobile-map-package.htm)). An .mmpk file can either be hosted on a portal and downloaded automatically prior to running the app or loaded onto the machine and placed into the user selected folder. This subsection describes using the [Create Mobile Map Package](http://pro.arcgis.com/en/pro-app/tool-reference/data-management/create-mobile-map-package.htm) geoprocessing tool specifically for the purpose of packaging the data that was created for the Offline Mapbook app. 

#### Including multiple maps
Because multiple maps were authored to be used for the Offline Mapbook app, multiple maps had to be specified when running the Create Mobile Map Package tool. The first parameter of the tool is 'Input Map' and can accommodate for the specification of multiple entries. By default, each dropdown will present a list of maps that exist within the current ArcGIS Pro project. For this mobile-map-packaging, each of the three maps was specified once.
![Multiple Maps](https://devtopia.esri.com/runtime/example-apps/blob/master/MulitpleMaps_MMPK.png)

#### Including the locator
Although a mobile map package supports multiple input locators, we simplified this process by creating a single, composite locator which references the four source locators being used. Given that this is the case, only the composite locator needed to be specified within the tool. Alternatively, the extra step of creating the composite locator and instead specifying the individual locators as inputs to the tool will work as well.

### Sharing the mobile map package
Once the .mmpk file has been created, ArcGIS provides two possible mechanisms for making a mobile map package available within a Portal for ArcGIS or on ArcGIS Online.

#### Using the ArcGIS Pro 'Share Package' tool
The first method for getting a locally-saved mobile map package to a Portal for ArcGIS or on ArcGIS Online is to 'push' it using a dedicated geoprocessing tool. This tool, called the [Share Package](http://pro.arcgis.com/en/pro-app/tool-reference/data-management/share-package.htm) tool takes an input .mmpk file (as well as a host of other types of package files created using ArcGIS) and uploads it to the desired destination. In lieu of the tool requesting credentials, these are instead retrieved from ArcGIS Pro itself. Since the credentials passed in to the current session of Pro dictate the destination Portal to which the package will be shared, it's helpful to be aware of with which credentials you're logged in before running the tool!

#### Uploading directly from the 'My Content' page
The second method for getting a locally-saved mobile map package to a Portal for ArcGIS or on ArcGIS Online is to 'pull' it using the [Add Item](http://doc.arcgis.com/en/arcgis-online/share-maps/add-items.htm) tool. This can be found from the 'My Content' page and is as simple as browsing for the local file, providing a title and some tags, and clicking 'ADD ITEM'.

## App Developer Patterns
Now that the mobile map package has been created and published, it can be downloaded by the app using an authenticated connection.

### Authentication - Android
When the mapbook app launches, it checks for the mobile map package (.mmpk) on the device.  The app will attempt to download the mobile map package from Portal. Authentication is handled using Integrated Windows Authentication. When [Portal is set up using IWA](http://server.arcgis.com/en/portal/latest/administer/windows/use-integrated-windows-authentication-with-your-portal.htm), users do not have to sign in to the app, they are automatically signed in using the same accounts they used to log into Windows. 
The app grabs the authenticated Windows credential and passes it to the ArcGIS Authentication Manager together with the Portal URI to authenticate the user
```CS
// Get default credential for the authenticated Windows user
var networkCredential = CredentialCache.DefaultCredentials.GetCredential(serviceUri, "Basic");

// Create ArcGIS Network credential
ArcGISNetworkCredential arcGisCredential = new ArcGISNetworkCredential
{
     Credentials = networkCredential,
     ServiceUri = serviceUri,
};

// Add the credential to the AuthenticationManager
Esri.ArcGISRuntime.Security.AuthenticationManager.Current.AddCredential(arcGisCredential);
```

### Mobile Map Packages
The offline mapbook in the app uses a [mobile map package](http://pro.arcgis.com/en/pro-app/help/sharing/overview/mobile-map-package.htm) composed of a locator and several maps. Each map contains a vector tile package representing base data, feature layers consisting of feature data about water systems and address points, and bookmarked viewpoints.

```cs
var mmpk = await MobileMapPackage.OpenAsync(mmpkFullPath);
AppViewModel.Instance.Mmpk = mmpk;
```
The mobile map package contents can be accessed after the mobile map package has loaded. Metadata about the package, like thumbnail and description, are displayed in the MainView by binding to the mmpk item. 

```xml
<!-- Mmpk Thumbnail area -->
<Grid>
	<Image Name="Thumbnail" VerticalAlignment="Center" HorizontalAlignment="Center" Width="300" Height="100"
	   Source="{Binding MmpkItem.Thumbnail, Converter={StaticResource RuntimeImageConverter}}"
	   Grid.Row="0"/>
</Grid>

<!-- Mmpk name area-->
<TextBlock Text="{Binding MmpkItem.Title}" Grid.Row="1" Style="{StaticResource WhiteText}"
		FontSize="27" FontWeight="Bold" VerticalAlignment="Top" TextWrapping="Wrap"
			   Margin="10,20,10,20" Foreground="#3F51B5"/>

<!-- Mmpk Description Area -->
<StackPanel Orientation="Vertical" Margin="10,0,10,0" Grid.Row="2">
	<TextBlock Text="{Binding MmpkItem.Description}" TextWrapping="Wrap" 
		   Style="{StaticResource GrayText}" Margin="0,20,0,0" />
	<StackPanel Orientation="Horizontal" Margin="0,20,0,0">
		<TextBlock Text="Maps: " Style="{StaticResource GrayText}" FontStyle="Italic"/>
		<TextBlock Text="{Binding MapItems.Count}" Style="{StaticResource GrayText}" FontStyle="Italic"/>
	</StackPanel>
</StackPanel>
```

### Identify
As the user taps on a map in the mapbook, the [identify](https://developers.arcgis.com/android/latest/guide/identify-features.htm) operation is used to retrieve all of the data for that location from the map's visible feature layers.  In this mobile map package, every map has multiple feature layers and so the method to identify features in all layers is used.  By extending the [```DefaultMapViewOnTouchListener```](https://developers.arcgis.com/android/latest/api-reference/reference/com/esri/arcgisruntime/mapping/view/DefaultMapViewOnTouchListener.html), the clicked location is used to identify features in the visible layers. 

```java
  private class MapTouchListener extends DefaultMapViewOnTouchListener {

    public MapTouchListener(final Context context, final MapView mapView) {
      super(context, mapView);
    }

    /**
     * When a user taps on the map, an identify action is initiated and
     * any features found are displayed in a callout view.
     * @param e - MotionEvent
     * @return boolean
     */
    @Override
    public boolean onSingleTapConfirmed(final MotionEvent e) {
      // get the screen point where user tapped
      android.graphics.Point screenPoint = new android.graphics.Point((int) e.getX(), (int) e.getY());

      ListenableFuture<List<IdentifyLayerResult>> identifyLayers = 
         mMapView.identifyLayersAsync(screenPoint,5d,true);

      identifyLayers.addDoneListener(new Runnable() {
        @Override
        public void run() {
          try {
         
            List<IdentifyLayerResult> results = identifyLayers.get();
  
            FeatureLayer featureLayer = null;
            
            // In this app, we only care about FeatureLayer results
            if (result.getLayerContent() instanceof FeatureLayer) {
                for (IdentifyLayerResult result : results){
                   featureLayer = (FeatureLayer) result.getLayerContent();
                   // a reference to the feature layer can be used, 
                   // for example, to select identified features
                   featureLayer.setSelectionWidth(3.0d); 
                }
            }         
 
          } catch (InterruptedException | ExecutionException ie) {
            handleError(ie);
          }
        }
      });

      return super.onSingleTapConfirmed(e);
    }
  }
```
The API provides the ability to identify multiple layer types, with results being stored in ```Layer.getSubLayerContents```. Developers should note that if they choose to identify other layer types, like ```ArcGISMapImageLayer``` for example, they would need to add that implementation themselves. (**Suggestion**: show an example code snippet demonstrating this).

### Callouts - Android
The ```MapView's``` [Callout](https://developers.arcgis.com/android/latest/api-reference/reference/com/esri/arcgisruntime/mapping/view/Callout.html) widget is used to display details about the identified features.  A ```Callout``` displays an Android View that contains text and/or other content. The behavior of the ```Callout``` is managed by the ```MapView``` but the callout's style can be modified as needed using the [```Callout.Style```](https://developers.arcgis.com/android/latest/api-reference/reference/com/esri/arcgisruntime/mapping/view/Callout.Style.html) class.  [```CalloutOut.ShowOptions```](https://developers.arcgis.com/android/latest/api-reference/reference/com/esri/arcgisruntime/mapping/view/Callout.ShowOptions.html) is used to control how the ```Callout``` is displayed (e.g. animation and centering behaviors).

```java
    // Get the callout from the MapView
    mCallout = mMapView.getCallout();

    // Create a style for the Callout
    callout.Style style = new Callout.Style(getContext());

    // Optionally set the dimensions
    style.setMinWidth(350);
    style.setMaxWidth(350);

    // Specify where to position the leader
    style.setLeaderPosition(Callout.Style.LeaderPosition.UPPER_MIDDLE);

    // Sets the location of the callout by specifying a Point in map coordinates. 
    // This is the Point the callout leader points to.
    mCallout.setLocation(resultPoint);

    // The calloutContent is a View you construct.
    // Content for the callout may be obtained 
    // from the FeatureLayer popups (see below)

    View calloutContent = customizedContent();
    mCallout.setContent(calloutContent);

    // Animate the display, but don't recenter the MapView when Callout is shown.
    mCallout.setShowOptions(new Callout.ShowOptions(true,false,false));

    mCallout.setStyle(style);

    mCallout.show();
```

Content for the callout comes from popups that have been configured in the map. 

```java
      if (result.getLayerContent() instanceof FeatureLayer) {
        featureLayer = (FeatureLayer) result.getLayerContent();
        List<Popup> popups = result.getPopups();
      
        for (final Popup popup : popups){
            PopupManager mPopupManager = new PopupManager(mContext, popup);
            List<Entry> entries = new ArrayList<>();
            List<PopupField> fields = mPopupManager.getDisplayedFields();
            for (PopupField field : fields) {
              Field.Type fieldType = mPopupManager.getFieldType(field);
              Object fieldValue = mPopupManager.getFieldValue(field);
              String fieldLabel = field.getLabel();
            }
        }
      }
```
![](https://devtopia.esri.com/runtime/example-apps/blob/master/callout.jpg)

### Side Panel - WPF
The information returned from the Identify call is displayed in a side panel. The panel appears when the user identifies one or multiple features, and is dismissed by tapping the x in the top right corner of the panel, or by tapping anywhere on the map where no identifiable features exist. The panel is contained in a StackPanel that is bound to the list of returned identified features. It's visibility is determined thought a ```CountVisibilityConverter``` which sets the visibility of the panel to false if the count of the identified features is zero. 

The navigation arrows' visibility is also bound through the ```CountVisibilityConverter```, dismissing them if only one feature has been identified. 

A second vertical StackPanel contained within the previsouly mentioned StackPanel, contains the data for the identified feature. A ListView with attributes if bound to the ```ActiveIdentifiedFeature.IdentifiedGeoElement.Attributes``` property in the MapViewModel. Tapping the ⬅️ or the ➡️ navigation arrows causes the ```ActiveIdentifiedFeature``` to change which through ```OnPropertyChanged``` triggers the binding to change the content of the ListView to the newly active feature. 

### TOC and Legends - WPF
For the purpose of this app, the Table of Contents and the Legend have been combined into one control. Using the WPF toolkit, a TOC with legend is implemented by binding the ```TableOfContents``` toolkit control to the ```MapView``` containing the active map. The ```ShowLegend``` boolean attribute determined if the legend (symbology) is displayed within the Table of Contents. By default, the TOC toolkit control has the default WPF style but it can be styled to match the application's Modern UI style. 
```xml
<esriUI:TableOfContents GeoView="{Binding ElementName=MapBookMapView}" ShowLegend="True"  
                                  Visibility="{Binding IsChecked, ElementName=toggleLegend, 
                                  Converter={StaticResource BooleanToVisibilityConverter}}"
                                  Width="300" Style="{StaticResource TOC}"/>
```


### Locator & Search
Location search is performed in the app through the use of predefined Locators. Distinction should be made between a Feature Search and a Locator Search. The Feature Search, which is not available in this application, searches for features based on predetermined attributes and it returns the entire GeoElement. The Locator Search, is used to search for a feature based on predefined attributes and returns a location (point) which coincides with the feature's label point. 

A TextBox control bound to a ```SearchText``` property allows user to input the search string. As the ```SearchText``` changes, autosuggestions are generated using the Locator's suggestions capabilities (if enabled when created in Pro)
```cs
private async Task GetLocationSuggestionsAsync(string userInput)
{
    if (this.LocatorInfo.SupportsSuggestions)
    {
        // restrict the search to return no more than 10 suggestions
        var suggestParams = new SuggestParameters { MaxResults = 10 };

        // get suggestions for the text provided by the user
        this.SuggestionsList = (await this.Locator.SuggestAsync(userInput, suggestParams)).ToList();
    }
}
```
The list of suggestions returned from the locator is presented to the user in a ListView. The user has the ability to select a suggestion and have that become the search string for the locator

```xml
<!-- Search Autocomplete Listbox-->
<ListView Width="300" ItemsSource="{Binding SuggestionsList}" Background="#3F51B5">
    <ListView.ItemTemplate>
        <DataTemplate>
            <Button Content="{Binding Label}" Style="{StaticResource ListViewButton}" FontSize="20" 
                    Command="{Binding DataContext.SearchCommand, 
                    RelativeSource={RelativeSource AncestorType=UserControl}}" 
                    CommandParameter="{Binding Content, RelativeSource={RelativeSource Self}}"/>
        </DataTemplate>
    </ListView.ItemTemplate>
</ListView>                      
```
When the search button is clicked, the ```SearchCommand``` in the ```MapViewModel``` passes the ```SearchText``` to the locator to perform the actual search. Multiple matches are returned with different accuracy scores. The first element with the highest accuracy score is returned to the user as the search result. 

```cs
private async Task GetSearchedLocationAsync(string searchString)
{
    // Geocode location and return the best match from the list
    var matches = await this.Locator.GeocodeAsync(searchString);
    var bestMatch = matches.FirstOrDefault();
}
```

### Bookmarks
The bookmarks implementation is a very straight forward. A ListView is bound to the Bookmarks property of the active Map. When a Bookmark is selected, the ```ZoomToBookmarkCommand``` on the ```MapViewModel``` sets the Viewpoint property to the Bookmark's Viewpoint
```xml
<ListView Width="300" ItemsSource="{Binding Map.Bookmarks}" Background="#3F51B5" 
          Visibility="{Binding IsChecked, ElementName=toggleBookmarks, 
          Converter={StaticResource BooleanToVisibilityConverter}}">
    <ListView.ItemTemplate>
        <DataTemplate>
            <Button Content="{Binding Name}" Style="{StaticResource ListViewButton}" FontSize="20" 
                    Command="{Binding DataContext.ZoomToBookmarkCommand, RelativeSource={RelativeSource AncestorType=ListView}}" 
                    CommandParameter="{Binding Path=Viewpoint}"/>
        </DataTemplate>
    </ListView.ItemTemplate>
</ListView>
```
```cs
public ICommand ZoomToBookmarkCommand
{
    get
    {
        return this.zoomToBookmarkCommand ?? (this.zoomToBookmarkCommand = new ParameterCommand(
        (x) =>
        {
            this.ViewPoint = (Viewpoint)x;
        }, true));
    }
}
``` 
## Platform Patterns

### Android

#### Storing credentials on the device

When it comes to securing personal information on an Android mobile device, the best option is to never store it on the device in the first place.  If sensitive data needs to be stored, then every precaution and best practice should be employed to make the data as secure as possible. To enable the best user experience in the mapbook app, 
the app stores credentials on the device upon downloading the mapbook from AGOL.  The stored credentials are subsequently used to check for updated mapbook versions. In this app, we demonstrate a pattern for securing credentials using Shared Preferences.  This only one of many ways to approach storing secure data on Android and it is not immune to malicious threats, especially if the device is rooted.  When choosing to store credentials on the device, it's important to consider the context of the mobile app, the environment in which it's used, the physical security of the device, and the data in your organization.  

Steps
 1. Use Android Keystore to manage keys used for encryption.
 2. Using keys from key store, encrypt data on device.
 3. Store encrypted data in the SharedPreferences.

User credentials are stored the first time the user downloads the mapbook from AGOL.  The app uses the credentials to check for updates the AGOL mapbook.  If an updated mapbook is available, the app will notify the user that a newer version is available and offer to download the latest version.





### WPF

#### Using Windows Authentication (Mara)

## App Architecture

### Android

### WPF

#### MVVM