# GET 
if database has one graph named Test:


![alt text](https://github.com/aashem/depmapper/blob/master/wiki/Screenshot%20from%202019-08-26%2012-41-18%20(1).png?raw=true "Graph named : Test ")

```
GET /api/mapping/list/          - Returns all graphs

GET /api/mappings/list/:name          - Returns graph with :name 

--------------

example: /api/mappings/list/          -This returns all graphs in database

returns: 

[{
        json: {
            elements: {
                nodes: [{
                        data: {
                            id: "1",
                            name: "1",
                            background - color: "#25ba0f"
                        },
                        position: {
                            x: 208,
                            y: 211
                        },
                        group: "nodes",
                        removed: false,
                        selected: false,
                        selectable: true,
                        locked: false,
                        grabbable: true,
                        pannable: false,
                        classes: "1"
                    },
                    {
                        data: {
                            id: "2",
                            name: "2",
                            background - color: "#2454ba"
                        },
                        position: {
                            x: 356,
                            y: 206
                        },
                        group: "nodes",
                        removed: false,
                        selected: false,
                        selectable: true,
                        locked: false,
                        grabbable: true,
                        pannable: false,
                        classes: "1"
                    },
                    {
                        data: {
                            id: "3",
                            name: "3",
                            background - color: "#ea0c0c"
                        },
                        position: {
                            x: 274,
                            y: 112
                        },
                        group: "nodes",
                        removed: false,
                        selected: false,
                        selectable: true,
                        locked: false,
                        grabbable: true,
                        pannable: false,
                        classes: "1"
                    }
                ],
                edges: [{
                        data: {
                            id: "e13",
                            source: "1",
                            target: "3",
                            name: ""
                        },
                        position: {
                            x: 0,
                            y: 0
                        },
                        group: "edges",
                        removed: false,
                        selected: false,
                        selectable: true,
                        locked: false,
                        grabbable: true,
                        pannable: true,
                        classes: ""
                    },
                    {
                        data: {
                            id: "e12",
                            source: "1",
                            target: "2",
                            name: ""
                        },
                        position: {
                            x: 0,
                            y: 0
                        },
                        group: "edges",
                        removed: false,
                        selected: false,
                        selectable: true,
                        locked: false,
                        grabbable: true,
                        pannable: true,
                        classes: ""
                    },
                    {
                        data: {
                            id: "e32",
                            source: "3",
                            target: "2",
                            name: ""
                        },
                        position: {
                            x: 0,
                            y: 0
                        },
                        group: "edges",
                        removed: false,
                        selected: false,
                        selectable: true,
                        locked: false,
                        grabbable: true,
                        pannable: true,
                        classes: ""
                    }
                ]
            },
            style: [{
                    selector: "node",
                    style: {
                        label: "data(name)"
                    }
                },
                {
                    selector: "edge",
                    style: {
                        curve - style: "bezier",
                        width: "5px",
                        line - color: "rgb(0,0,0)",
                        target - arrow - color: "rgb(0,0,0)",
                        target - arrow - shape: "triangle",
                        label: "data(name)"
                    }
                },
                {
                    selector: "node#1",
                    style: {
                        shape: "ellipse",
                        background - color: "rgb(0,0,0)",
                        border - width: "2px",
                        border - style: "solid"
                    }
                },
                {
                    selector: "node#2",
                    style: {
                        shape: "ellipse",
                        background - color: "rgb(0,0,0)",
                        border - width: "2px",
                        border - style: "solid"
                    }
                },
                {
                    selector: "node#3",
                    style: {
                        shape: "ellipse",
                        background - color: "rgb(0,0,0)",
                        border - width: "2px",
                        border - style: "solid"
                    }
                }
            ],
            zoomingEnabled: true,
            userZoomingEnabled: true,
            zoom: 1,
            minZoom: 1,
            maxZoom: 10,
            panningEnabled: true,
            userPanningEnabled: true,
            pan: {
                x: 0,
                y: 0
            },
            boxSelectionEnabled: true,
            renderer: {
                name: "canvas"
            },
            hideEdgesOnViewport: false
        },
        name: "Test",
        __v: 0,
        id: "5d63a8fb53047f2a4ea5cea2"
    }
```
# POST

Graphs have two attributes:

    json : ' '

    name : String

    Json contains all the JSON data from the cytoscape cy.json() method

api/mapping/list/:id  

ID:s are automatically generated in database when graph is posted without ID attribute

default empty graph returned by cytoscape.js

```
   style:[ 
      { 
         selector:"node",
         style:{ 
            label:"data(name)"
         }
      },
      { 
         selector:"edge",
         style:{ 
            curve-style:"bezier",
            width:"5px",
            line-color:"rgb(0,0,0)",
            target-arrow-color:"rgb(0,0,0)",
            target-arrow-shape:"triangle",
            label:"data(name)"
         }
      }
   ],
   zoomingEnabled:true,
   userZoomingEnabled:true,
   zoom:1,
   minZoom:1,
   maxZoom:10,
   panningEnabled:true,
   userPanningEnabled:true,
   pan:{ 
      x:0,
      y:0
   },
   boxSelectionEnabled:true,
   renderer:{ 
      name:"canvas"
   },
   hideEdgesOnViewport:false
}
```



# PUT

if we make any changes to Graph that is already saved in the database

![alt text](https://github.com/aashem/depmapper/blob/master/wiki/Screenshot%20from%202019-08-26%2012-41-18.png?raw=true "Graph named : Test ")

#### Change color of NODE 3

![Alt Text](https://github.com/aashem/depmapper/blob/master/wiki/Screenshot%20from%202019-08-27%2011-01-13.png?raw=true "graph named: Test")


```

api/mapping/list/:id          -Sends graph as JSON and OVERWRITES all changes

 data: {
                            id: "3",
                            name: "3",
                            background - color: "#ea0c0c"
                        },

changes to : 

data: {
                            id: "3",
                            name: "3",
                            background - color: "#ffd51c"
                        },

```