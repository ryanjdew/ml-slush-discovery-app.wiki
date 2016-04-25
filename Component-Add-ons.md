Currently in the dev branch of the ml-slush-discovery-app there is the addition of the RegisteredComponents service. It is intended as simple way to add to extend the application. You can create an angular component as the guide at https://docs.angularjs.org/guide/component outlines and be sure to add it to the app.components angular module. Using angular.run you can then call RegisteredComponents.registerComponent as shown below to signify how your angular component should be called. 

The options that you want to pass to RegisteredComponents.registerComponent are as stated below:

  - **name** the display name in the window of the page
  - **html** the html for calling your component
  - **extendPage** the page or view that you want your component to show up on ('root.search', 'root.detail')
  - **active** a value that can be changed to deactivate your component under circumstances should you choose to.

Below is an example maps component that makes use of the ml-google-maps-ng:

```javascript
(function() {
  'use strict';

  var componentInfo = {
    name: 'Search Map',
    html: '<search-map facets="ctrl.response.facets"></search-map>',
    extendPage: 'root.search',
    active: true
  };
  angular.module('app.components')
    .run(['RegisteredComponents', function(RegisteredComponents){
      RegisteredComponents.registerComponent(componentInfo);
    }])
    .component('searchMap', {
      template: '<ml-google-search-map map="$ctrl.myMap.map" ' +
                'options="$ctrl.myMap.options" facets="$ctrl.facets" ' +
                ' markers="$ctrl.myMap.markers" bounds-changed="$ctrl.boundsChanged(bounds)" ' +
            'show-context-menu="$ctrl.resetMap()" ' +
            'selections="$ctrl.myMap.selections"> ' +
            '</ml-google-search-map> ' +
            '<ml-google-search-map-legend facets="$ctrl.facets"></ml-google-search-map-legend>',
      controller: ['$scope', '$window', function($scope, $window) {
        var ctrl = $scope.$ctrl;
        var initMapOptions = {
          center: new $window.google.maps.LatLng(37.09024, -95.712891),
          zoom: 1,
          mapTypeId: $window.google.maps.MapTypeId.ROADMAP
        };

        ctrl.myMap = {
          map: null,
          options: angular.extend({}, initMapOptions),
          markers: [],
          selections: []
        };

        function hasMarkers() {
          var mapItems = _.filter(ctrl.facets, function (facet) {
            return facet.boxes;
          });
          return mapItems.length > 0;
        }

        $scope.$watch(function() { return ctrl.facets; }, function(newVal) {
          if (newVal) {
            componentInfo.active = hasMarkers();
          }
        });

        ctrl.boundsChanged = function() {
          // place your geospatial search code here, and make that update $scope.myFacets
        };

        ctrl.resetMap = function() {
          ctrl.myMap.options = angular.extend({}, initMapOptions);
          angular.forEach(ctrl.myMap.selections, function(overlay, index) {
            overlay.setMap(null);
          });
          ctrl.myMap.selections.length = 0;
        };
      }],
      bindings: {
        facets: '='
      }
    });

}());
```
