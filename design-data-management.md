# 2019-07-16 Classroom Admin DB Integration

  ISSUES	1. adm-data.Load()
            * load loki tables at app initialization
            * ViewMain subscribes to load event
            * ViewMain et al render on load event
            * ViewMain et al update display via data publish
            * UR/Server handles everything (save, sync) behind the scenes
        
            * proper UID generator
            
          2. Student login tokens
            * GroupsList needs to be able to generate tokens
          
          3. student login/home page
            * students need a login
            * after they login they see a list of their models
            * what should the routes be?
                # => login + list of models (after login)
                #/model/<model-id> => model URL?
                
          4. model load
            *	select model from home page
            * How do you return to home page?
            
          5. Set resources for classroom via UI.
            * Save resource setting on checkbox click.
          

# THE BASIC LOOP

LOAD_DATA - ur system calls the LOAD_DATA hook defined in ViewMain (or wherever)

  UR.Lifecycle('LOAD_DATA',(data)=> {
    // this code will fire during the LOAD_DATA PHASE
    // which occurs BEFORE React even starts any rendering of anything
    // to ensure data is present

    // do initial mode setting that will affect LATER rendering styles
    // flags to set 
  });

  UR.OnDataBaseUpdate('ADMIN', (admdata)=> {
    // this fires when the ADMIN data set has new data!
    // at this point, you can use this to set React stuff
    // by parsing data and using setState() to make React
    // draw its elements

    // optimization: data might have some way of determing
    // what changed e.g
    if (admdata.teachers) {}
    if (admdata.classrooms) {}
    if (admdata.groups) {}
    // ...
    if (admdata.classroomResources) {}
  });

  NAMING THOUGHTS -
  parts of things that go into a method name
  * action-noun or noun-action, unambiguous which is the noun and which is the action
  * state: pending, promise, or request
  * code mechanism: listener, handler, pattern

# HOW TO SHIM THIS IN UNTIL URSYS IS WORKING

##  adm-data.Load
  const LoadData = (data) => {
    /* current hardcoded data stuff */
  };

  // FAKE THE CALL
  LoadData(); // will become UR.LifeCycle('LOAD_DATA', LoadData);

## ViewAdmin.jsx Load
   in constructor:


# API STUFF
* what to name all the UR functions, partiular for URDATA SYNCHED LOADS




# IMPLEMENTATION

ADMDATA.Load()

STUDENT LOGIN/HOME PAGE

MODEL LOAD

* copy/paste model URLs for sharing


To LISTEN/RECEIVE ADMIN DATA
* subscribe to the 'ADMIN:UPDATED' system event
* // Admin Data Module
  let db_admin = {}; 
  
  UR.DB_Subscribe('ADMIN:UPDATED', localHandler);
  // in class definition
  localHandler(data) {
    // save a local instance if you need to refer
    // to it later
    db_admin = data.db_admin;
    // UR.Pub('ADM_DATA_UPDATED');
  }
  
  ADMData.GetClassroomsByTeacher = teacherId => {
    return db_admin.classrooms.filter( 
      cls => cls.teacherId === teacherId 
    );
  }
  
  // Component
  UR.DB_Subscribe('ADMIN:UPDATED', AdmDataUpdated);
  //  UR.Sub('ADM_DATA_UPDATED', AdmDataUpdated);
  // we're going to
  AdmDataUpdated() { 
    classrooms = ADM.GetClassrooms();
    this.setState(classrooms: data.classrooms);
  }

To USE ADMIN DATA in a component
* Call AdminData methods that are defined to return data structure. They are *GUARANTEED* to be up-to-date.
* NOTE: Components rerender data only on receive of 'ADMIN:UPDATED'

To CHANGE ADMIN DATA
* Use UR wrapped call UR.DB_GetObject('ADMIN',(data)=>{});
* when the function is executed by UR, it will then check the data object for changes and update itself consistently
* after the object is updated, UR will fire the related 'ADMIN:UPDATED' system event

To RENDER NEW ADMIN DATA
* subscribe to the 'ADMIN:UPDATED' system event
* setState() so React renders its view defined in render()

TRAFFIC COP MODEL
---
AdminData is the ONLY module that will use the UR.DATABASE calls and events
AdminData will publish its own DERIVED event calls that drive UI changes when the database updates
These derived event calls are defined based on the groups that have changed (e.g. the original groups object, maybe DERIVED group objects if there are any components that depend on them)

ADMINDATA EMITTED EVENT TYPE: BASE DATABASE OBJECT has changed
ADMINDATA EMITTED EVENT TYPE: DERIVED DB OBJECT has changed (e.g. filtered list of classrooms has changed)
ADMINDATA EMITTED EVENT TYPE: DERIVED COMPONENT DISPLAY DATA STRUCTURE has changed (e.g. teacher is selected)

Question: in the case of a teacher selected

* any related display elements in other components need to know to update
* PATTERN NOTE: the source component that receives the SELECT TEACHER events as part of local UI never sets its state directly IF that state impacts other components. In this case, it fires a change to ADMIN DATA (or a VIEWMODEL manager that is tied closely to admindata) and it updates state on RECEVING the appropriate event.ADMDATA

Eg. instead of code like this:

  onclick = read a value, setState to update value in control, then pub event 'something happened'

...you write...

  onclick = read a value, call VIEWMODEL changeValue(), and let the related EVENT come back to trigger the update of control.

Because this ensures (1) reduces change of async order of operation errors which also (2) reduces the need for component coupling in unsavory ways (props, call chains, event multiplication


