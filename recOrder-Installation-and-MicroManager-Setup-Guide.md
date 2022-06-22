This guide will walk through a complete recOrder installation consisting of:
1. Installing and launching the latest stable version of `recOrder` via `pip`. 
2. Installing a compatible version of `MicroManager` and LC device drivers.
3. Connecting `recOrder` to `MicroManager` via a `pycromanager` connection.

Before you start you will need a machine with Windows 10, a Meadowlark DS5020 connected to a liquid crystal device, and a microscope system compatible with `Micromanager`. 

# Install recOrder software

(Optional but recommended) install [anaconda](https://www.anaconda.com/products/distribution) and create a virtual environment  
```
conda create -y -n recorder python=3.9
conda activate recorder
```

Install `napari` and `recOrder`:
```
pip install "napari[all]"
pip install recOrder-napari
```

Check your installation:
```
napari -w recOrder-napari
```
should launch napari (may take 15 seconds on a fresh installation) with the recOrder plugin in "Offline" mode. 
 
# Install and configure MicroManager

Install `Micromanager 2.0` nightly build `20210713` (https://micro-manager.org/Micro-Manager_Nightly_Builds). 

**Note:** We have tested recOrder with `20210713`, but most features will work with newer builds. We recommend testing a minimal installation with `20210713` before testing with a different nightly build or additional device drivers. 

Before launching `Micromanager`, download these three files (Meadowlark device adapters and calibration files) and place them into your `Micromanager` folder (likely `C:\Program Files\Micro-Manager-2.0.1_2021_07_13` or similar). 

Launch `Micromanager`, open `Devices > Hardware Configuration Wizard...`, and add the `MeadowlarkLcOpenSource` device to your configuration. Confirm your installation by opening `Devices > Device Property Browser...` and confirming that `MeadowlarkLCOpenSource` properties appear. 

2. Create a new channel group with whatever name you desire and add find the property *MeadowlarkLcOpenSource-String send to -.* Feel free to add any other relevant properties, but this is the bare minimum needed for calibration. Hit “OK” when finished.

![](https://github.com/mehta-lab/recOrder/blob/main/docs/images/create_group.png)


3. Name each preset “State0”, “State1”, … , “State4” and add the corresponding “state0”, “state1” into the  “*MeadowlarkLcOpenSource-String send to –“* property.

![](https://github.com/mehta-lab/recOrder/blob/main/docs/images/create_preset.png)


1. You will need to enable port access so that micromanager can communicate with recOrder through the pycromanager bridge. To do so open MM and navigate to *Tools > Options* and check the box that says Run server on port 4827

![](https://github.com/mehta-lab/recOrder/blob/main/docs/images/run_port.png)

4. Once you have completed these steps you are now ready for calibration.