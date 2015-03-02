Project Nayan,'having eyes' (Sanskrit), compares two web pages by applying image processing techniques mainly Pixel Comparison and Image Segmentation techniques(@Alpha)).  

User can define his tests as features:scenario in 'NayFeatures.feature' file and implement respective methods in '*.nayan.stepDefinitions.NayanStepDefinitions' class file. 

'@Before' every scenario, scenario folder is created in 'resources.base_Images.scenarioDirectory_V*', 'resources.current_Images.scenarioDirectory_V*' and 'resources.incompatible_Images.scenarioDirectory_V*' respectively. 

All the screenshots captured during the scenario and saved in the Scenario folder depending on the 'Image_Type' specified in 'Nayan.properties' file. 

If the 'Image_Type' is specified as 'Current_Image' in 'Nayan.properties' then Image comparison takes place for the screenshots captured '@After' the scenario is completed and the difference image is saved in the scenario folder of 'Incompatible_Images' folder.