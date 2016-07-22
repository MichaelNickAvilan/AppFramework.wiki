#Interface
The Interface classes, allows the developers to create Interfaces using simple javascript objects. The core class is Container.

##Container
Methods:
1. HGroup. The propertied needed to create en horizontal group are:
* $id: String: The id of the HBox
* $childs: Array: Array of objects
* $props: Array: Array of inline CSS props
* $container: String: Id of the HTML container to render th HBox
* $click: :Method: Click callback method
* $class: String: CSS Class
2. VGroup
3. Canvas
4. addElement
5. propertyExists

### HGroup ussage
The following code creates an horizontal container with two texfields.

```
var hg=Containers.HGroup(
  "container_div2"
   [
    { 
      id:'textField1_txt', props:[], readonly:false, placeholder:'Some text', restrict:'', val:'custom value',
      className:'css class', change:callback
    }
    {
      id:'textField1_txt', props:[], readonly:false, placeholder:'Some text', restrict:'', val:'custom value', 
      className:'css class', change:callback
    }
  ]
  );
```

##Supported Form Fields
* TEXT
* NUMBER
* TEXT AREA
* RICH TEXT
* COMBO
* PHONE
* DATE
* DATERANGE
* FILE
* DATERANGERESTRICT

### TEXT object params: 
1. fieldId: String
2. name: String
3. order: Number
4. required: String
5. restrict: "NameCharactersAndNumbers"
6. type: 'NUMBER'

### NUMBER object params:
1. fieldId: String
2. name: String
3. order: Number
4. required: String
5. restrict: String
6. type: "TEXT"

### TEXTAREA object params:
1. fieldId: String
2. name: String
3. order: Number
4. required: String
5. restrict: "NameCharactersAndNumbers"
6. type: "TEXT AREA"

### RICH TEXT object params:
1. fieldId: String
2. name: String
3. order: Number
4. required: String
5. restrict: String
6. type: "RICH TEXT"

### COMBO object params:
1. fieldId: String
2. name: String
3. options: Array
4. order: Number
5. required: String
6. type: "COMBO"

#### The COMBO options array:
Is an array of objects. The object params are:
1. name
2. value

### PHONE object params:
1. country: String 
1. fieldId: String
2. name: String
3. order: Number
4. required: String
5. type: "PHONE"

#### Supported countries
* Country: Colombia, Value: CO
* Country: United States, Value: US
* Country: Panamá, Value: PA
* Country: Costa Rica, Value: CR
* Country: Paraguay, Value: PY
* Country: Chile, Value: CL
* Country: Brasil, Value: BR
* Country: Argentina, Value: ARG

### DATE
1. fieldId: String
2. name: String
3. order: Number
4. required: String
5. type: "DATE"

### DATERANGE object params:
1. fieldId: String
2. name: String
3. order: Number
4. required: String
5. type: "DATERANGE"

### DATERANGERESTRICT object params:
1. fieldId: String
2. name: String
3. order: Number
4. required: String
5. from: DATE
6. to: DATE
6. type: "DATERANGERESTRICT"

### FILE object params:
1. config: Object
2. fieldId: String
3. name: String
4. order: Number
5. required: String
6. type: "DATERANGERESTRICT"

#### The config object
params:
* type
The allowed types are:
* IMAGE
* OFFICE
* PDF