InputData is a library for describing data and checking and reading it.

Generally it is used by creating subclasses of InputData.ParameterInput

Example:
```python
class DistributionClass(InputData.ParameterInput):
   """
     Description of class
   """
```

After they are created they need to be initialized by calling the class
method createClass.

Example:
```python
DistributionClass.createClass("DistributionClass",
                              contentType=InputData.StringType)
```

Alternatively, InputData.parameterInputFactory can be used to both
subclass ParameterInput and to call createClass.

Example:
```python
DistributionClass = InputData.parameterInputFactory("DistributionClass",
                                            contentType=InputData.String)
```

After that the subclasses of ParameterInput can have subnodes and parameters
added.

Parameters are added with the addParam that takes the name and the type.

Example:
```python
DistributionClass.addParam("distribution_name", InputData.StringType)
```

The content type and the parameter type are subclasses of InputData.InputType.

There are several predefined types including InputData.StringType and
InputData.IntegerType and InputData.FloatType.

There is an enum type maker that can be used to create types that only
allow from a list of strings.

Example:
```python
YesOrNoType = InputData.makeEnumType("YesOrNo","YesOrNoType",["yes","no"])
```

To create a subnode, first create it, and then add it to the parent node with 
adSub

Example:
```python
metricInput = InputData.parameterInputFactory("Metric", contentType=InputData.StringType)
metricInput.addParam("class", InputData.StringType, True)
metricInput.addParam("type", InputData.StringType, True)
inputSpecification.addSub(metricInput)
```


Where to put code:

The standard method for defining these is to add a class method called
getInputSpecification

Example:
```python
class Something(SomeBase):
  @classmethod
  def getInputSpecification(cls):
    """
      Method to get a reference to a class that specifies the input data for
      class cls.
      @ In, cls, the class for which we are retrieving the specification
      @ Out, inputSpecification, InputData.ParameterInput, class to use for
        specifying input of cls.
    """
    inputSpecification = InputData.parameterInputFactory(cls.__name__, ordered=False, baseNode=InputData.RavenBase)
    inputSpecification.addParam("name", InputData.StringType, True)
    return inputSpecification
```

For classes where they should inherit from the base class, they can get the
parent input specification, and use that as a start.

Example:
```python
  @classmethod
  def getInputSpecification(cls):
    inputSpecification = super(ComparisonStatistics, cls).getInputSpecification()
    inputSpecification.addParam("something", InputData.IntegerType)
    return inputSpecification
```


Reading data from XML files

First, create a class instance.  Then use the parseNode function on
the XML node.  After that, the children can be checked with the
subparts variable, or parameters can be checked with the
parameterValues variable.  The main data will be stored in the value
variable.  There are also functions getName() that gets the subnode's
name and findFirst that finds the first subnode with the given name.

Example XML:
```XML
<NDCartesianSpline>
   <dataFilename type="PDF">2DgaussianCartesianPDF.txt</dataFilename>
</NDCartesianSpline>
```

Example Reading:
```python
paramInput = NDCartesianSpline.getInputSpecification()()
paramInput.parseNode(xmlNode)
dataFilename = paramInput.findFirst('dataFilename')
if dataFilename != None:
  self.dataFilename = os.path.join(self.workingDir,dataFilename.value)
  functionType = dataFilename.parameterValues['type']
```

Example Reading subnodes:
```python
for child in paramInput.subparts:
  if child.getName() == 'Metric':
    metricType = child.parameterValues['type']
    metricText = child.value
```