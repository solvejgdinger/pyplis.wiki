## Default camera types
The default camera types are required for automatic assigning images to different image lists (e.g. 'dark image', 'background', 'on', 'off', ...) depending on key words in the filename. The keyword definitions for currently six default cameras types are defined in `pyplis\data\cam_info.txt` where new custom types can be added analogously. Details on how to define a new camera can be found in the [here](https://pyplis.readthedocs.io/en/latest/tutorials.html).

Default camera types
* ecII
* pco
* hd_new
* usgs
* ecII_new_test
* comtessa

## Custom import methods
Some types might need custom import methods (e.g. if all the information cannot be accessed from the filename). These methods need to be defined in `pyplis/custom_image_import.py`

The custom import methods follow all this basic structure
```python
def <load_your_camera>(file_path, meta={}, **kwargs)
    """    
    Parameters
    ----------
    file_path : str
        image file path 
    meta : dict 
        optional, meta info dictionary to which additional meta
        information is supposed to be appended
    
    Returns
    -------
    tuple
        2-element tuple, containing:
            
            - ndarray, image data
            - dict, dictionary containing meta information
    """
    <your_custom_import_functions>
    return (img, meta)
```

In the definition of the function, the readin method, basic post-processing (e.g. rotation) or additional information for the meta file can be defined. The return object can be directly used to initialise a pyplis.Img object. 

For the default camera type (single *.fts images with meta data inside the header), this can look as the following
```python
def load_ecII_fits(file_path, meta={}, **kwargs):
    """Load NILU ECII camera FITS file and import meta information"""
    hdu = fits.open(file_path)
    ec2header = hdu[0].header 
    img = hdu[0].data
    hdu.close()
    gain_info = {"LOW"  :   0,"HIGH" :   1}
    meta["texp"] = float(ec2header['EXP'])*10**-6        #unit s
    meta["bit_depth"] = 12
    meta["device_id"] = 'ECII'        
    meta["file_type"] = 'fts'
    meta["start_acq"] = datetime.strptime(ec2header['STIME'],\
                                                    '%Y-%m-%d %H:%M:%S.%f')
    meta["stop_acq"] = datetime.strptime(ec2header['ETIME'],\
                                                    '%Y-%m-%d %H:%M:%S.%f')
    meta["read_gain"] = gain_info[ec2header['GAIN']]
    meta["pix_width"] = meta["pix_height"] = 4.65e-6 #m
    meta.update(ec2header)                
return (img, meta)
```