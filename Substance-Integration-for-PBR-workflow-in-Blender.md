![](https://github.com/rommany/blender-substance-integration/blob/master/icons/substance_designer.png?raw=true)
![](https://github.com/rommany/blender-substance-integration/blob/master/icons/substance_painter.png?raw=true)
![](https://github.com/rommany/blender-substance-integration/blob/master/icons/blender.png)

Integration of Allegorithmic's
[Substance Automation ToolKit](https://support.allegorithmic.com/documentation/display/SAT/Automation+Toolkit+Home)
into [blender](https://www.blender.org)

Requires pip install at blender python to install pysbs.
`cd /Applications/Blender.app/Contents/Resources/2.79/python/bin`

`wget https://bootstrap.pypa.io/get-pip.py`

`./python3.5m get-pip.py`

`./pip install "/Applications/Substance Automation Toolkit/Python API/Pysbs-2017.2.2.zip" --find-links "/Applications/Substance Automation Toolkit"`

Current status:

Blender UIs for sbsbaker, sbscooker, sbsrender

TODO: 
1. Contextual baking with [sbsbaker](https://support.allegorithmic.com/documentation/display/SAT/sbsbaker)
2. Re-patch substance painter outputs to Blender PBR cycles shader.
3. Contextual creation of Substance Designer Files.
4. Substance Lib in Blender GUI.
5. Assign substance contextually in blender.
6. Bake substances and re-patch to cycle nodes.

![](https://github.com/rommany/blender-substance-integration/blob/master/screenshots/Screen%20Shot%202018-02-10%20at%2020.04.18.png)

![](https://github.com/rommany/blender-substance-integration/blob/master/screenshots/Screen%20Shot%202018-02-10%20at%2020.04.29.png)
![](https://github.com/rommany/blender-substance-integration/blob/master/screenshots/Screen%20Shot%202018-02-10%20at%2021.47.26.png)

![](https://github.com/rommany/blender-substance-integration/blob/master/screenshots/Screen%20Shot%202018-02-10%20at%2022.36.01.png)