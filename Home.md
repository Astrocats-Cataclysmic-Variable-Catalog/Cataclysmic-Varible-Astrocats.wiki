# Welcome to the Cataclysmic-Varible-Astrocats wiki!

Below I will instruct you on how to use the code provided or the original astrocats code to produce a catalog of your own. 

You start by cloning the repository with git clone. The repository I worked on functions on Python 3.7 and use of any newer versions of python could lead to compatibility issues. If you clone from the cataclysmic repository, some setup steps may be skipped. 

`git clone https://github.com/astrocatalogs/astrocats.git`

`cd astrocats/astrocats`

`git clone https://github.com/astrocatalogs/supernovae.git`

or 

``git clone https://github.com/Astrocats-Cataclysmic-Variable-Catalog/Cataclysmic-Varible-Astrocats``

Make sure you are in the astrocats/(object name) folder. Next install the r requirements.txt and perform the setup command, 

`pip install -r requirements.txt`

Run the python import tasks internal command below in order to figure out if the code has been downloaded correctly. If everything is correct, then you should have an astrocats identifier pop up along with the internal command running no objects. If you get an error that says no folder directory “internal” skip this step and move to the next step. 

`python -m astrocats cataclysmic import --tasks internal`

Or

`python -m astrocats (insert object name here) import --tasks internal`

Before running the code for you object, there is a certain level of setup required. First change all the names within the folders to the object you wish to make a catalog of. For example, the script supernovae.py to cataclysmic.py or the variable within these python scripts Supernovae(entry) to Cataclysmic(entry). This step is not required but will lead to clearer understanding of the code. Next, construct a file within the input directory labeled (object name here)-external. An example being cv-external. This is where copies of the data will be stored for the system to read in. Also make sure folders labeled internal and external are within this folder. 

Next look at the files labeled non-(object name)-prefixes.json and non-(object name)-types.json and edit them so that your object is no longer represented in these folders. Also make sure that any other possible object types or prefixes are represented here. 
The files rep-folders.txt and repos.json still in the input folder, are the next important files. Read them and remember the year names. These names will have to be used in creating and naming folders in the output directory. Any objects beyond 2019 will end up in the before 1990 folder, but these dates will be unrepresented in the catalog. Be sure to add these folder directories to the output directory. Reminder, the output directory is outside the input directory. 

Next is the tasks.json file in the input directory. This is one of the most important files in the import function and it corresponds to the tasks folder in the directory outside the input directory. These tasks go to each individual online catalog and reads in all the data from these catalogs. Each Task in the tasks.json file will run the corresponding task in the tasks folder. You may remove any tasks you do not want to run in your import function by removing it from the tasks.json file. Be sure though to include merge_duplicates and cleanup tasks. 

The tasks in the tasks folder is a python script. Each python script will have to be tailor made for each online catalog you wish to add to your catalog; however you may use existing task files as a base to work off of. These files are complex and require their own explanation, but a quick identifier of the important functions will be provided here. Load the url and use beautiful soup to get the raw data. Note there are some websites where this will not work. Read through the beautiful soup, understand its layout and start sorting the data you want. It is important that after you have filtered for the specific type of object you are looking for, you add this line of code, 

`name = catalog.add_entry(star_name)`

This must be done after otherwise different types of objects will be included in your data. You may include as much or as little information as you want (ra, dec, mag, discovery date, atels), all that’s required is the above line of code. catalog.entries[name].add_quantity will assign the rest of your information to the name of the specified object. The final line here will save all the entries. 

`catalog.journal_entries()`

Make a task python file for each online catalog source you wish to have in your catalog. If you have a scientific paper with a list of objects on it, then go to or make a folder within the input/(object name)-external labeled ASCII and include a csv of the table. If this table creates future problems or is not in a csv file format, you may need to include it in a separate folder and make a separate task to read this data in. Then update the tasks.json file in the input folder to reflect the tasks you wish to run. It may be easier to run each task individually to ensure that it is read in correctly. Use the code below to run a specific task. 

`python -m astrocats (object name) import --tasks (task)`

Example,

`python -m astrocats cataclysmic import --tasks asassn`

It may take some time to debug the importing functions, but once it is done, run the following code below. 

`python -m astrocats cataclysmic import`

If everything is done correctly, you should see json files appear in the year folders you made in the output directory. This is as far as the import command will take you, next we have to use the script functions which are located outside the folder directory with your object name. 

There are two scripts folders, general scripts which are located in the astrocats/scripts directory and catalog specific scripts which are located in the astrocats/(object name)/scripts. You need to run each script individually if you want what the script will bring to your catalog. We will not be covering specific scripts since they are used for more advanced catalog options like spectra, histograms, ect. We will focus on general scripts. In the astrocats/scripts folder, there are several scripts. The first important one is the webcat.py. This is run first, and will take all the data within the output director and turn it into a catalog. Before you can run this file, you must edit it to include your object. At the top of the page, you must find the arguments handler. Once you do add in the following lines, 

`elif args.catalog == '(object name command prompt identifier)':`

`    moduledir = '(object name you used for the directory folder)'`

`    modulename = '(object name to be used as an identifier)'`

`    moduleurl = '(website hosting catalog (unimportant can leave a fake one))’`

`    moduletitle = '(title of object)'`

An example would be the cataclysmic variable argument listed below,

`elif args.catalog == 'cv':`

`    moduledir = 'cataclysmic'`

`    modulename = 'cv'`

`    moduleurl = 'csv.space'`

`    moduletitle = 'Cataclysmic'`

After this has been made, you run the script below. There may be compatibility issues or decoding issues. For decoding issues, use utf8 when you are opening a file. 

`python -m astrocats.scripts.webcat -c (object name command prompt identifier)`

Example:

`python -m astrocats.scripts.webcat -c cv`

This script, when finished, will make a catalog.json file in the astrocats/(object name)/output directory. If you have photometry data or spectra data attached to your catalog entries, webcats will not work. The code has only been updated to work with basic ra, dec, discovery date and magnitude information. If you wish to add spectrometry or any other complex data to your catalog, you will have to update these parts of the code. If you are using the code example from supernovae, none of it is updated. 

The next script is the hosts script. This is unnecessary to run if you are using basic data. Since our catalog only contained basic data, we did not run it and don’t know its function. 

The hammertime script is the next important script. The hammer time script will generate images of the finding charts of all your objects in the catalog. If you want to have finding charts for your object, be sure to add the argument to the file as depicted in the webcat section. These finding charts will be located in the astrocats/(object name)/output/html directory in multiple different file formats. 

`python -m astrocats.hammertime.webcat -c cv`

The bilbliocat script will generate a biblio.json file containing all of the references for each source in your catalog in the astrocats/(object name)/output directory. It is to note that this file is not a bibliography, but a json file that is to be read in by your website to generate a list of papers to where each file came from. You must add an argument to the file like in the rest of the script. For more detail, see the webcat section. This argument however, will only require that you add the modulardir variable and none of the other three. You will also need an ads.key file from the link specified [here](https://ui.adsabs.harvard.edu/#user/settings/token). You will need an ads account to acquire this key. After your key has been generated and downloaded, place it in the astrocats/scripts folder. Once all this is done, you can run the script below. 

`python -m astrocats.scripts.bibliocat -c cv`

There are more scripts, but none of them were used in the making of the cataclysmic variable catalog so knowledge on their function is limited. 

This is the end of using the python scripts provided by github. Next you will need a website server to host your catalog. Once you have acquired one, you will have to put the catalog.json file and the biblio.json file onto that server along with the website files. It is suggested to use the supernovae website as a base and adjust it as you see fit since that website file has already been constructed to support the reading and implementing of the json files. You will need to edit the website file to have the file directory that pulls the json files be redirected to the new json files you have uploaded. It is highly suggested for this portion of the catalog development that you bring on a website designer to help you prepare the website. 

The code is auto updated through github actions. 
