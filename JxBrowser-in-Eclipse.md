# JxBrowser in Eclipse

1. Run Eclipse and select a workspace:
__![](https://storage.googleapis.com/cloud.teamdev.com/images/jxmaps/eclipse/eclipse1.png)__
2. Create a new Java Project:
__![](https://storage.googleapis.com/cloud.teamdev.com/images/jxmaps/eclipse/eclipse2.png)__
3. Enter Project name and click Finish button:
__![](https://storage.googleapis.com/cloud.teamdev.com/images/jxmaps/eclipse/eclipse3.png)__
4. Open Project Properties dialog:
__![](https://storage.googleapis.com/cloud.teamdev.com/images/jxmaps/eclipse/eclipse4.png)__
5. Click Add External JAR... button to add JxBrowser JAR files to the project and click OK button:
__![](https://storage.googleapis.com/cloud.teamdev.com/images/jxmaps/eclipse/eclipse5.png)__
6. Create a new HelloWorld class and click Finish button:
__![](https://storage.googleapis.com/cloud.teamdev.com/images/jxmaps/eclipse/eclipse6.png)__
__![](https://storage.googleapis.com/cloud.teamdev.com/images/jxmaps/eclipse/eclipse7.png)__
7. Insert the code of the HelloWorld:
__![](https://storage.googleapis.com/cloud.teamdev.com/images/jxmaps/eclipse/eclipse8.png)__

HelloWorld source code:

```java
import com.teamdev.jxmaps.*;
import com.teamdev.jxmaps.swing.MapView;

import javax.swing.*;
import java.awt.*;

public class HelloWorld extends MapView {
  public HelloWorld(MapViewOptions options) {
    super(options);
    setOnMapReadyHandler(new MapReadyHandler() {
      @Override
      public void onMapReady(MapStatus status) {
        if (status == MapStatus.MAP_STATUS_OK) {
          final Map map = getMap();
          map.setZoom(5.0);
          GeocoderRequest request = new GeocoderRequest(map);
          request.setAddress("Kharkiv, UA");

          getServices().getGeocoder().geocode(request, new GeocoderCallback(map) {
            @Override
            public void onComplete(GeocoderResult[] result, GeocoderStatus status) {
              if (status == GeocoderStatus.OK) {
                map.setCenter(result[0].getGeometry().getLocation());
                Marker marker = new Marker(map);
                marker.setPosition(result[0].getGeometry().getLocation());

                final InfoWindow window = new InfoWindow(map);
                window.setContent("Hello, World!");
                window.open(map, marker);
             }
          }
      });
    }
 }
        });
    }

    public static void main(String[] args) {

        MapViewOptions options = new MapViewOptions();
        options.importPlaces();
        final HelloWorld mapView = new HelloWorld(options);

        JFrame frame = new JFrame("JxMaps - Hello, World!");

        frame.setDefaultCloseOperation(WindowConstants.EXIT_ON_CLOSE);
        frame.add(mapView, BorderLayout.CENTER);
        frame.setSize(700, 500);
        frame.setLocationRelativeTo(null);
        frame.setVisible(true);
    }
}
``````````````````

8. Run HelloWorld:
__![](https://storage.googleapis.com/cloud.teamdev.com/images/jxmaps/eclipse/eclipse9.png)__
9. You should see a Java window with embedded Map component where sample map is loaded:
__![](https://storage.googleapis.com/cloud.teamdev.com/images/jxmaps/eclipse/eclipse10.png)__