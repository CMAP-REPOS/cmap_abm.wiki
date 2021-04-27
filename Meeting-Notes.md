## 04/23/21
  - xxx

## 04/09/21
  - Survey visualizer now up and running, including for both surveys
  - Tour rate is low
    - too many full time workers staying home 
    - Needed to do a more convenience / targeted sample in the end to get enough sample
    - Let's calculate gps underreporting correction factor
    - Mark can work on this with Leah, but will need to be added to the contract
    - Only 60% of workers going to work, should be more like 70 to 80%
    - Results for students too low as well
  - Other survey processing revisions
    - Check intrazonal skim distances since something funny around 2 miles
    - Spot check some zones
    - Survey does not have some counties so update the worker expansion weights
    - Joint tours are low
    - Need to update results for the 8 time periods
    - Will get transit boarding numbers from the OBS for comparison
    - Will be good to compare demographics from the survey as well - zero worker HHs, HHs by size, age, etc.
  - Are in the process of calibrating the TBM with this data so there may be some boosting knowledge that we can reuse
    - Should be done within the next few months and will share results with this project team as well
  - Mark estimate trip generation model as a function of income, age, etc and then apply to identify trip underreporting bias
  - Next up, process on-board survey to calculate updated mode choice targets
  - Not much progress on the migration to the new EMME procedures since Andrew was on vacation
  - Asim training after next asim release
    - I'll create a doodle poll for scheduling
    - 2 hour training, then homework, then another 2 hour training

## 03/26/21
  - CMAP Model on RSG Server
    - Andrew and Leah downloaded the existing CMAP model on RSG's server 
    - Andrew configured and started a run 
    - Will check the outputs next week

  - Network Skimming Procedures
    - Andrew just getting started on updating network skimming procedures
  - HTS Processing 
    - Leah ran the CMAP HTS through the SPA (survey processing application) tool
    - Leah/Binny described the SPA algorithm, person type coding logic, and mode and purpose crosswalks
    - Initial summaries show a weighted person tour rate of 1.28 persons per tour and a household trip rate of 8 trips per household
      - The tour and trip rates are slightly on the lower side. Typically a person tour rate of 1.35 and a household trip rate of 9-10 is expected. This could be due to the underestimation of stops. The survey also doesn't report trips for all preschoolers. Craig noted that some respondents reported 'not traveling' on the survey day which may not be true.
      - The survey respondents had the option to use GPS-app, or complete the survey online or via phone. The survey mode variable is not available
    - The mode and purpose summaries by trip and tours seem reasonable. The transit mode share is ~6%. Leah will check on Loop trips/tours. TNC trip share is ~0.7% 
    - The trip mode X tour mode summary may include combinations not allowed in the model (e.g., SOV trip on Transit tours). The mode combinations that are not allowed will be reallocated when creating mode choice targets for calibration. The mode choice targets will also incorporate transit information from the on-board survey. Craig will share the OBS if not shared already
    - The person type distribution looks reasonable. Leah will update SPA to include preschoolers. Part-time worker share seems a bit high. Leah will try a 30-hour per week threshold to code part-time status and compare it against the 35-hour threshold
    - Will stand up the ABM Visualizer next and perform QA/QC on HTS processing
  - CMAP Update
    - Posted PopulationSim setup to GitHub
    - Preparing input files for setup with the new zone system
      - Done with synthetic population
      - subzone and landuse file in progress
      - Will get started on Emmebank after next week


## 03/12/21
  - Leah started on the survey processing
    - Will join the surveys and use the ipf weights
    - Starting with the MWCOG ActivitySim Python SPA scripts
    - Plan to get the data in order and setup the survey visualizer for the team to review
  - Andrew just starting on the network modeling updates
  - I need to work on finalizing the plan
  - Craig shared model setup on CMAP server
    - Leah to download and run on our server
  - Craig shared a ranking of policy needs for motorist fee projects:
    - VMT charge based on income
    - Vehicle type charge (gas versus EV) - maybe a probability lookup table based on household and trip characteristics and based on the travel survey
    - Cordon pricing (charge for operating within area) - would be good to get more details so we can figure out how to code scenarios in the model
    - Carbon tax
    - Cordon pricing (charge to enter)
    - Time-of-day charge

## 03/05/21
  - @CMAP working on getting new zone system data together
  - @CMAP is going to grant us access to their server for running the model
  - Discussed [model update plan](https://resourcesystemsgroupinc-my.sharepoint.com/:w:/g/personal/ben_stabler_rsginc_com1/EXKsRaFYjiJMlL5unnwl9fcBR2IrNNOx_IBtUtwdrMr3nw?email=Ben.Stabler%40rsginc.com&e=YwCJ14) (restricted access)
  - Will TNC to transit be in the model?  Yes it can, although it can get complicated and so we'll need to sort out the design once we get the initial system up and running
  - Plan looks good so we can get started
  - @Ben to finalize plan
  - @Leah to get started on the survey data processing
  - @Craig to share the updated survey files with some additional data cleaning
  - @Andrew to get started on the EMME network modeling update procedures
  - @Binny to provide support

## 02/26/21
  - We'll use this GitHub site for managing and running the project
  - Model inputs
    - Craig send latest version of the ABM to RSG, as well as the HH survey, and new zone system
    - Will need to sign NDA
    - CMAP to update inputs to use new zone system - land use, syn pop, networks
  - Discussed work-in-progress [model update plan](https://resourcesystemsgroupinc-my.sharepoint.com/:w:/g/personal/ben_stabler_rsginc_com1/EXKsRaFYjiJMlL5unnwl9fcBR2IrNNOx_IBtUtwdrMr3nw?email=Ben.Stabler%40rsginc.com&e=YwCJ14) (restricted access)
     - I'm putting the revisions into the doc, but here are some key points:
     - keep TAPs and time periods
     - Assign highway user classes by VOT bins but also create VOT+income bin matrices for post-processing
     - Assign transit user classes by income categories
     - Should we swap out the existing macro-based highway and transit procedures with SANDAG's new EMME modeller toolboxes?
     - Should we do multiple transit path sets or just one (all modes) like before?  Can we test various transit path building options to select the best approach?
     - We plan to keep the transit capacity, crowding, and reliability approach, but maybe try new the EMME stuff (like MTC)
     - How should we phase the model transition?  Asim setup first, network improvements, etc?
     - Need to talk through the accessibilities approach next week
  - Let's talk again next week so we can keep the project moving along

## 02/12/21
  - Project kickoff meeting
  - Key model needs / requirements
    - Equity and inclusive growth (often defined using Census GIS SES data)
    - Transit subsidies by operator, TOD, users (income)
    - Road user charges by income
    - Use ABM for large policies
  - SEMCOG Asim model recently built
    - Started with TAZ level model and now switching to 30 minutes, 3 zones, adding telecommute, TNCs    
  - Income class assignments good for policy analysis
    - Both highway and transit
    - Could do VOT classes instead and back into (post-process) income shares
  - Likely keep 8 time periods for highway and transit
  - TAPs
    - Drop all the station coding stuff except station type (pole, shelter, station, etc...)
    - Dropping TAPs means a smaller EMME license
    - But TAPs good for transit modeling so maybe keep?
    - Could try the DaySim 2 zone approach (MAZs and TAZs only) with some improvements to better model walk access time
    - TAPs important for transit project analysis
    - Could maybe simulate transit walk times like before?
  - 5500 taps, 3600 tazs
  - Keep MAZs and active transportation / allstreets
  - Accessibilities and nearby MAZ impedances
    - Re-implement custom CMAP code to asim calculator
    - Re-implement custom CAMP code to python - WFRC micromobility python code or PSRC pandanas or EMME 
    - Check on EMME enhanced network model cost for this feature
  - Asim setup
    - Start with asim example and switch out land use, syn pop, and modes
    - Then go through each submodel and build a comparison table
  - Toll assignments
    - Not enough toll users in assignment results
    - Drop toll/non-toll in mode choice and switch to VOT classes
    - We switched to SOLA assignment as well
    - Path based assignment is good for select link analysis
  - Macros
    - Update to Python as it makes sense but not a high priority
  - Set up an Asim training, 2 to 4 hours 
  - Make sure move to new zone system is in the update
  - CMAP already using populationsim
  - We will use the Asim SPA Python survey processing code and RSG survey visualizer
  - We can look into Replica and IL statewide model external flows, district flows later during validation
  - Let's start on the EMME network modeling updates earlier rather than later
  - Craig talk with policy folks again
  - I'll work on a model update plan
  - We'll schedule a bi-weekly meeting
