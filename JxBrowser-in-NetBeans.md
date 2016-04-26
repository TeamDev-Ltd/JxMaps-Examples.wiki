# JxBrowser in NetBeans

1. Run NetBeans and create a new Java project:
![](https://storage.googleapis.com/cloud.teamdev.com/images/jxmaps/netbeans/netbeans1.png)
2. Enter Project name and click Finish button:
![](https://storage.googleapis.com/cloud.teamdev.com/images/jxmaps/netbeans/netbeans2.png)
3. Add the required libraries:
![](https://storage.googleapis.com/cloud.teamdev.com/images/jxmaps/netbeans/netbeans3.png)
![](https://storage.googleapis.com/cloud.teamdev.com/images/jxmaps/netbeans/netbeans4.png)
4. Create HelloWorld class:
![](https://storage.googleapis.com/cloud.teamdev.com/images/jxmaps/netbeans/netbeans5.png)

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
5. Run HelloWorld program:
![](https://storage.googleapis.com/cloud.teamdev.com/images/jxmaps/netbeans/netbeans55.png)
![](https://storage.googleapis.com/cloud.teamdev.com/images/jxmaps/netbeans/netbeans6.png)