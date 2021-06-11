# Documentation
## FirmwareLab configuration files
The filename should always be `firmware.lab`.  
At the beginning of configuration file `firmware.lab` (hereinafter - "fwlab conf") you should write parameter `EnableFirmwareLab` with value `True` or `1`.  
Then, you can use Presets and Components.

### Components
Components are parts of firmware, includes some files.  
They have variations that users can choose between.  
This is easier to understand with an example. I've already write an example in README:  
> you can add some variations of one component  
(for example: insert into firmware GApps and MicroG) and write a configuration file `firmware.lab`.  
Then, users can open a ZIP-archive with your firmware in MtkFwTools FirmwareLab, choose components (in the example above, they can choose which of services to use: GApps or MicroG) and pack the firmware by pressing a button "Build".

To add a component, you need to declare it first. Syntax:
```
Component_{NAME}[={AFFECTED FILE 1};{AFFETCED FILE 2}...]
```
Example:
```
Component_Services=InstallServices.zip;META-INF/com/google/android/update-script;/system/framework/services.jar
```

Now, you need to add variations of the component:
```
Component_{NAME}_{NUMBER}={VARIATION FILE 1}->{RESULT FILE 1}[;{VARIATION FILE 2}->{RESULT FILE 2}]
# OR
Component_{NAME}_{NUMBER}={VARIATION FILE 1}[;{VARIATION FILE 2}]
```
Example:
```
Component_Services_1=Gapps_pico.zip->InstallServices.zip;META-INF/fwlab/update-script-gapps->META-INF/com/google/android/update-script;system/framework/services_original.jar->system/framework/services.jar
#... (Component_Services_2)
# OR
Component_Services_1=Gapps_pico.zip;META-INF/fwlab/update-script-gapps;system/framework/services_original.jar
Component_Services_2=Microg.zip;META-INF/fwlab/update-script-microg;system/framework/services_spoofing_signature.jar
```

### Presets
Presets are optional.  
They consist of components variations.  
Declaration syntax:
```
Preset_{NAME}={Component1:{NAME}_{VARIATION}}[;{Component2:{NAME}_{VARIATION}}]
```
Example:
```
Preset_Full=Services_1;Camera_2;Keyboard_1;Gallery=2
Preset_NoGoogle=Services_2;Camera_1;Keyboard_3;Gallery=2
Preset_Minimal=Services_2;Camera_1;Keyboard_2;Gallery=1
```

### Standards
1. Names of components and presets should contain ONLY latin letters (A-Z, a-z);
2. The file looks better, when presets are written above components;
3. Separate presets from components and components from each other with newline:  
```
EnableFirmwareLab=1

Preset_Abc=Jkl_1;Mno_1
Preset_Def=Jkl_2;Mno_2
Preset=Ghi=Jkl_3;Mno_3

Component_Jkl
Component_Jkl_1=files1.zip
Component_Jkl_2=files2.zip
Component_Jkl_3=files3.zip

Component_Mno
Component_Mno_1=script1
Component_Mno_2=script2
Component_Mno_3=script3
```
