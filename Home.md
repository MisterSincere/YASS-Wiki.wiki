**Welcome** to the Wiki of our YASS CWEEN.

# Contents #
1. [Introduction](#1-introduction)
2. [Structure](#2-structure)   
    2.1. [Static/File Structure](#21-staticfile-structure)    
    &ensp;&ensp;2.1.1. [Conventions](#211-conventions)   
    &ensp;&ensp;2.1.2. [Scene Manager](#212-scene-manager)   
    &ensp;&ensp;2.1.3. [Scene](#213-scene)   
    &ensp;&ensp;2.1.4. [Asset Database](#214-asset-database)   
    &ensp;&ensp;2.1.5. [Scene Nodes](#215-scene-nodes)  
    2.2. [Loading Structure](#22-loading-structure)   
    &ensp;&ensp;2.2.1. [Asset Blackboxing](#221-asset-blackboxing)  
    &ensp;&ensp;2.2.2. [Loader Abstraction](#222-loader-abstraction)  
    &ensp;&ensp;2.2.3. [Consumer](#223-consumer)  
    &ensp;&ensp;2.2.4. [Factories](#224-factories)  
    &ensp;&ensp;2.2.5. [Scene Manager Loader](#225-scene-manager-loader)  
    &ensp;&ensp;2.2.6. [Scene Loader](#226-scene-loader)  
    &ensp;&ensp;2.2.7. [Asset Database Loader](#227-asset-database-loader)  
3. [Workflow](#3-workflow)  
    3.1. [Namespace](#31-namespace)  
    3.2. [Include Setup](#32-include-setup)  
    3.3. [Loading: Preparation](#33-loading-preparation)  
    &ensp;&ensp;3.3.1. [Memory](#331-memory)  
    &ensp;&ensp;3.3.2. [Scene Manager Consumer](#332-scene-manager-consumer)  
    3.4. [Loading: Start](#34-loading-start)   
    3.5. [Cleanup](#35-cleanup)  
4. [Assets](#4-assets)  
    4.1. [Expansion](#41-expansion)  
    4.2. [Featured](#42-featured)  
    &ensp;&ensp;4.2.1. [Shaders](#421-shaders)  
    &ensp;&ensp;4.2.2. [Materials](#422-materials)  
    &ensp;&ensp;4.2.3. [Meshes](#423-meshes)  
    &ensp;&ensp;4.2.4. [Fonts](#424-fonts)  
    &ensp;&ensp;4.2.5. [Animations](#425-animations)  
5. [Attachments](#5-attachments)  
    5.1. [Expansion](#51-expansion)  
    5.2. [Core](#52-core)  
    &ensp;&ensp;5.2.1. [Renderable](#521-renderable)  
    &ensp;&ensp;5.2.2. [Relative Transform](#522-relative-transform)  
    5.3. [Featured](#52-featured)  
    &ensp;&ensp;5.2.1. [Area Trigger](#521-area-trigger)  
    &ensp;&ensp;5.2.2. [Audio](#522-audio)  
    &ensp;&ensp;5.2.3. [Audio Cycler](#523-audio-cycler)  
    &ensp;&ensp;5.2.4. [Debug Details](#524-debug-details)  
    &ensp;&ensp;5.2.5. [Camera Dolly](#525-camera-dolly)  
    &ensp;&ensp;5.2.6. [Light Source](#526-light-source)  
    &ensp;&ensp;5.2.7. [Navmesh](#527-navmesh)  
    &ensp;&ensp;5.2.8. [Navmesh Agent](#528-navmesh-agent)  
    &ensp;&ensp;5.2.9. [Screen Fade](#529-screen-fade)  
    5.4. [Text](#54-text)  
    &ensp;&ensp;5.4.1. [Text](#541-text)  
    &ensp;&ensp;5.4.2. [Cursor](#542-cursor)  
6. [Input](#6-input)   
    6.1. [Generic Input Provider](#61-generic-input-provider)   
    6.2. [YAML Input](#62-yaml-input)   
7. [Scripted Interactions](#7-scripted-interactions)  
    7.1. [The Message](#71-the-message)   
    &ensp;&ensp;7.1.1. [Event Context](#711-event-context)  
    &ensp;&ensp;7.1.2. [Scene Context](#712-scene-context)  
    &ensp;&ensp;7.1.3. [Scene Manager Context](#713-scene-manager-context)  
    7.2. [Declaration](#72-declaration)  
    7.3. [Examples](#73-examples)  
8. [Console](#8-console)  
    8.1. [Expansion](#81-expansion)  
    8.2. [Featured Commands](#82-featured-commands)  


# 1. Introduction #
The **YA**ML-**s**cene-**s**tructured **c**ontent-**we**althy **en**vironment (YASS CWEEN) is a YAML- and JSON-( ͡° ͜ʖ ͡°)based entity-component system for the Gospel graphics library. It features an easily extendable attachment- and asset structure for dynamic virtual environments alongside an asynchronous content management system for reduced loadtime.



# 2. Structure #
In general a YASS CWEEN's structure is divided into two different structures.  
One is the *Static Structure* which is composed of components which hold either the scene data or do everything that is needed to manage a scene (e.g. scene swapping, ticking, time management). It is also coherent to the YAML file structure, meaning that there is one component for every file type and vice versa. This comes naturally with the fact that the files describe the content of the *Static Structure*. So the *File Structure* can be seen as a representation of the *Static Structure* to the user.  
The *Loading Structure* on the other hand contains other components which read in the YAML-files and load the specified assets and scene structure. It can be said that the *Static Structure* is basically the result and description (*File Structure*) of the query, which is processed by the *Loading Structure*.

## 2.1. Static/File structure ##
At its core, a YASS CWEEN is composed of three different file formats:
* one [*Scene Manager*](#212-scene-manager)
* a collection of [*Asset Databases*](#214-asset-database)
* a collection of [*Scenes*](#213-scene)

![Static structure](https://git.cg.cs.tu-bs.de/Teamprojekte/YASS/raw/aefc2d812fe447cbf8ff0d3980a28211b0f3ca97/wiki/static_structure.png)

### 2.1.1. Conventions ###
Each YAML (or JSON) file is required to provide two pieces of meta information to ensure proper loading.
```
format: <type>
version: <version>
```

### 2.1.2. Scene Manager ###
The *Scene Manager* defines the start point of the specified application. It also maintains a *Shared Asset Database* that may be referred to by all Scenes it owns, except for the Loading Scene, which is initialized independently and is allowed to complete loading before the *Shared Asset Database*.

#### Format ####
The meta head for a *Scene Manager* is as follows:
```
format: SceneManager
version: 0.1  # Check current version here
```
The file body supports the following descriptors:
- `shared-assets` is a **list of paths** to asset database files which are merged into the *Shared Asset Database* upon loading.
- `loading-scene-path` is the **path** to a scene file which is independent to the *Shared Asset Database*.
- `initial-scene` sets the **name** which scene should be activated immediately upon completion of its load process.
- `scenes` contains a **set of scene definitions** according to the following pattern:  
    `"<scene-name>": { "yaml-file": "<path to scene yaml>", "load-on-startup": "<true/false>" }`  
    Where `load-on-startup` determines wether the scene should be loaded and the structure built upon startup (true), or upon first activation (false).
- `inputs` see [YAML Input](#62-yaml-input) for more details


### 2.1.3. Scene ###
A *Scene* file fully describes a cohesive environment comprised of different *Scene Nodes* and their properties/attachments. Each scene may also include a number of *Asset Databases* which are merged into its *Private Asset Database*. This database will pass all requests it cannot satisfy to the *Shared Asset Database*. Communication between different *Private Asset Database* is forbidden.
    
![Static structure](https://git.cg.cs.tu-bs.de/Teamprojekte/YASS/raw/8599d4f1a527babc8d79079d756e1a6f97e97ad6/wiki/Scene.png)

#### Format ####
The meta head for a Scene is as follows:
```
format: Scene
version: 0.1 #Check current version here
```
The Scene file consists of two top-level entries:
- `assets` is a **list of relative paths** to asset database files which are merged into the Scene's `Private Asset Database` upon loading.
- `scene-structure` provides a **list of <i>Scene Nodes</i>**


### 2.1.4. Asset Database ###
An *Asset Database* provides different types of assets to the scene files' `scene-structure`. The assets can be accessed via an id. If an *Asset Database* is linked within a scene manager file its assets are *shared* available to all scenes of this *Scene Manager*. If it was linked within a scene file its assets are *private* and can only be accessed by that very *Scene*.   
The *Asset Database* manages by default:
- [Shaders](#421-shaders)
- [Materials](#422-materials)
- [Meshes](#423-meshes)
- [Font Assets](#424-fonts)
- [Animations](#425-animations)  [[deprecated]]

But it may be expanded to support any type of Asset (see [Asset Expansion](https://git.cg.cs.tu-bs.de/Teamprojekte/YASS/wiki/Home#41-featured)).

#### Format ####
The meta head of an *Asset Database* is as follows:
```
format: AssetDatabase
version: 0.1  #Check current version here
```
Every entry in this format refers to one type of asset. Check out the [default assets](#42-featured) in the Workflow chapter to get more informations about the default assets named above and the [Asset Expansion](#41-expansion) section to learn how to add your own asset type.

### 2.1.5. Scene Nodes ###
A *Scene Node* is defined within the `scene-structure` segment of a scene file as follows:
```
"<path>/<name>":
    create-on-demand: "<true/false>"       # optional, default: true
    "<attachment-type>":
        <properties>
    <...>
```
Each *Scene Node* is named by the full path at which it should be placed in the *Scene*. The *Scene Node* itself is internally managed as an `Gospel::AdvancedSceneGraphNode`. If you want the *Scene Node* to render something you can specify under `mesh` the name of the mesh or shape or even down to the submesh (mesh.shape.submesh). `materials` can then hold a list of materials, where the first references the first mesh and so on. If more meshes than materials are defined, every next mesh will be using the last material defined in the list.  
Each object referenced in the path must have been created prior within the file: `parent/child` requires a preceding definition of `parent`.  
An *Attachment* is attached to its parent and open for any shenanigans you want to do with it. Some featured attachments are:
- [Area Trigger](#)
- [Audio](#)
- [Audio Cycler](#)
- [Debug Details](#)
- [Camera Dolly](#)
- [Light Source](#)
- [Navmesh](#)
- [Navmesh Agent](#)
- [Screen Fade](#)
- [Text](#)

## 2.2. Loading structure ##
The main thing of the *Loading Structure* is.. well you guessed it: Loaders! First we will show you two classes that abstract the loaders. Since you will need to implement them when adding your own asset types.
YASS CWEEN does implement the loaders for the *Scene Manager*, *Scene*, *Asset Database* and the default assets (see [4.2](#42-featured)). The `SceneManagerLoader` is the one you will start by yourself and is then going to trigger:
- `AssetDatabaseLoader` for every asset database file specified in `shared-assets` which will be merged into one asset database called the *Shared Asset Database*.
- `SceneLoader` for the *Loading Scene*, *Initial Scene* and every other scene in the `scene-structure` segment with `load-on-startup` set to true.
    - Every *Asset Database* specified in the scene file will trigger an `AssetDatabaseLoader` and will be merged into the current scene's *Private Asset Database* on completion.
    - When all assets have been loaded the `SceneLoader` will build the structure of the scene and let the `SceneManager` consume the scene on completion or for the *Loading Scene* the `SceneManagerLoader`.

An `AssetDatabaseLoader` will search for the first registered `AssetLoaderFactory` that knows the current asset type that occured while reading the file. If a factory knows the asset type, we will use this factory to construct an *Asset Loader* for that asset type and start it. If no factory was found to know this type it will skip this asset type. An `AssetDatabaseLoader` is finished once all its *Asset Loaders* are finished.

Lets give a little overview:  

![Loading Structure](https://git.cg.cs.tu-bs.de/Teamprojekte/YASS/raw/a6044e0415aad2348f8a03c6ae6e8f2ad5431d20/wiki/loading_structure.png)

The registered factories are accessed via the static atttributes that the factories hold themselves.


### 2.2.1. Asset Blackboxing ###
Assets, something that is missing in the above overview. But kind of on purpose since an asset representation isn't really part of a loading structure. The reason for this chapter is that every asset is a total blackbox to the loaders, which is why we need you to wrap every instance of your asset.
```
class IAsset {
public:
    IAsset(std::string const& name) : name(name) {}
    std::string getName() { return name; }
    
    inline virtual std::type_index getStorageType() const = 0;
    inline virtual std::string getStorateTypeName() const = 0;
    
private:
    std::string name;
};
```
You will find this abstract type all over the place during loader implementation, since the abstract loader version does know only very little of your asset type. Informations that are needed when e.g. trying to access an asset or serializing an asset, need to be implemented:
- `getStorageType()` should return the [type_index](https://en.cppreference.com/w/cpp/types/type_index) of your asset type
- `getStorageTypeName()` should return a unique id string representing your asset type in e.g. yaml files

The following class is the one you should use in your *Asset Loader*. It provides default implementation that wraps your asset pointer and gives information on your asset type:
```
template<typename AssetType>
class Asset
    : public IAsset<AssetType> {
    Asset(std::string const& name, std::string const& assetTypeName, AssetType* value)
        : IAsset(name)
        , m_pValue(value)
        , m_typeSpec(TypeSpecT<AssetType>(assetTypeName))
    {}
    
    virtual ~Asset() {
        RELEASE_S(m_pValue);
    }
    
    // Standard override done here
    inline virtual std::type_index getStorageType() const override {
        return m_typeSpec.index;
    }
    inline virtual std::string getStorageTypeName() const override {
        return m_typeSpec.name;
    }
    
    // Will be used when the name of this Asset was mentioned in a file
    inline virtual AssetType* getValue() const {
        return m_pValue;
    }
    
protected:
    AssetType* m_pValue;
    TypeSpecT<AssetType> m_typeSpec;
};
```
You can see that all methods of `IAsset` have been implemented so you can just instantiate it to wrap your asset:
```
YourAssetType* pYourAsset = new YourAssetType(...);
// After you are done creating your asset wrap it (#noplastic)
IAsset* pAsset = new Asset<YourAssetType>(name, pYourAsset);
```
`TypeSpecT` is just a struct that helps YASS keeping track of name <=> type relations. Names are mostly used during loading from yamls and types are useful at runtime to store/categorize and serialize.

### 2.2.2. Loader Abstraction ###
Let's dive right into the first abstraction of a loader for `ResultType`.
```
class Interruptable {
public:
    Interruptable() { Interruptables.insert(this); }
    virtual ~Interruptable() { Interruptables.erase(this); }
    
    // Just abort everything, kind of like reset() but in every case
    virtual void interrupt() = 0;
    
    static void interruptAll(bool del = false);
    
protected:
    static std::set<Interruptable*> Interruptables;
};


template<typename ResultType>
class Loader
    : public Interruptable {
public:
    // This is the method were you create your asset.
    // It will be called e.g. when this loader was provided for a specific asset type occured
    // an asset database yml file
    virtual bool startLoading(App* application = nullptr, Consumer<T>* callMeMaybe = nullptr) = 0;
    
    // Implement a strategy to reset the loader to a state at which startLoading() can be used again.
    virtual bool reset() = 0;
    
    // Returns the resulting asset
    virtual ResultType* getResult() = 0;
    
    virtual bool isResultReady() const {
      return getState() == LoaderState::RESULT_READY;
    }

    virtual bool isIdle() const {
      return getState() == LoaderState::IDLE;
    }

    virtual bool isBroken() const {
      return getState() == LoaderState::BROKEN;
    }

    virtual bool isBusy() const {
      return getState() == LoaderState::BUSY;
    }
    
    // Provides information on the current state of the loader
    virtual LoaderState getState() const = 0;

    // Provides a type string for this loader
    virtual std::string getTypeId() const = 0;
}    
```
The `startLoading(..)` method is what should manage the loading process. How and when you will actually load what part of `T` is totally in your hands. But once you are finished you need to either call the `Consumer<T> callMeMaybe` or set the state to `RESULT_READY` if you know that another procedure will ping this class later to get the result. Internally we rely mostly on the `Consumer<T>` strategy, what is important to have in mind, when it comes to expanding your YASS CWEEN. Another problem with this loader could be that you need more informations (e.g. a filepath, a YAML node etc.). For that purpose a subclass of `Loader` named `ParameterizedLoader` was declared:
```
template<typename ResultType, class ... Parameters>
class ParameterizedLoader
    : public Loader<ResultType> {
public:
    // This method can take any parameters you want to
    virtual bool configure(Parameters... parameters) = 0;
    
    // Typical implementation:
    // return configure(parameters) && startLoading(application, callback);
    virtual bool startConfigured(Parameters... parameters, App* application = nullptr, Consumer<T>* callMeMaybe = nullptr) = 0;
};
```
So with that abstract class you have an opportunity to give the loader more details on how to load `ResultType` e.g. the YAML node. Let's have an example for a generic asset loader:
```
class AssetLoader
    : public ParameterizedLoader<IAsset, std::string const& /* name */, std::string const& /* filePath */>
    , Gospel::Updateable
{
public:
    virtual IAsset* getResult() { return m_pResult; }
    
    virtual bool configure(std::string const& name, std::string const& filePath) override {
        // store informations
    }
    
    virtual bool startLoading(App* application, Consumer<IAsset>* callback = nullptr) override {
        m_loaderState = LoaderState::LOADING;
        application->addUpdateable(this);
        // store callback if not nullptr
        // prepare loading process
    }
    
    virtual bool startConfigured(std::string const& name, std::string const& filePath, App* application, Consumer<IAsset>* callback = nullptr) override {
        return configure(name, filePath) && startLoading(application, callback);
    }
    
    virtual bool reset() override {
        // delete already created asset details
        // reset filepath etc.
        m_loaderState = LoaderState::IDLE;
    }
    
    virtual std::string getTypeId() const override {
        return "myAsset";
    }
    
    virtual LoaderState getState() const override {
        return m_loaderState;
    }
    
    virtual void update(Gospel::OGLContext* context, double globalGameTime) override {
        // make your loading count... and done
        if(ready) {
            m_pResult = new Asset<YourAssetType>(nameToFindUnder, m_pYourAssetResult);
            
            // If we have a consumer let him consume
            if(callback) {
                callback->onEvent(m_pResult, this);
            }
            
            // We are done here
            application->removeUpdateable(this);
        }
    }
    
private:
    LoaderState m_loaderState;
    YourAssetType* m_pYourAssetResult;
    IAsset* m_pResult;
    // ...
};  
```

Did you mind the complicated asset storing? See [AssetBlackboxing](#226-asset-blackboxing) for more details if you like.

### 2.2.3. Consumer ###
`startLoading(...)` does not return any result immediately. This way you do not need to load everything within a single tick. But because of that we need another strategy of how to get the result. One would be to ask the loader every tick if he has finished loading. But in this chapter we look at *Consumer* which can be passed into `startLoading(...)` at the beginning and will be called per convention once the loader has finished.
```
template<class... EventParameters>
class Listener {
    virtual void onEvent(EventParameters... params) = 0;
};

template<typename T>
class Consumer
    : Listener<T*, Loader<T>*> {
public:
    virtual App* getApplication() const = 0;
    
    virtual void consume(T* t, Loader<T>* loader) = 0;
    
    inline void onEvent(T* t, Loader<T>* loader) override {
        ...
    }
};
```
Where:
- **T** is the type you want to consume (e.g. the *Scene Manager*).
- **consume(...)** can do whatever you want to do with `T`.
- **onEvent(...)** will deligate to `consume(...)` next tick.
- **getApplication()** needs to be implemented in order to make `onEvent(...)` work.

Why scheduling `consume(...)` with `onEvent(...)`?   
The loader needs to be deleted somewhere and this can be anywhere since we do not even know if you will consume. Maybe you do not even use a *Consumer* and the loader needs to exist a little longer. So when using a *Consumer* the best way would be that this *Consumer* deletes the loader. But a normal callstack would look like this:  
*Loader::update()  
-> Consumer::consume()  
----> delete Loader  
-> return*  
But now it cannot return since the loader it wants to return to is invalid memory!  
That is why `onEvent(..)` is called instead of directly calling `consume(..)`. That way you can delete the loader since it does not appear in the current call stack. Of course you do need to unregister it as updateable, otherwise it will find again invalid memory.


### 2.2.4. Factories ###
Sometimes we need a little bit more of these fine onion slices of abstraction to make even more expansion possible.

#### Asset Loader Factory ####
An *AssetDatabaseLoader* will iterate through the static `AssetLoaderFactory::RegisteredFactories` attribute to find a factory that knows the current asset type. This `AssetLoaderFactory` will then be asked to construct an `AssetLoader` for that specific asset; hence the name.
```
class AssetLoaderFactory
    : public YGenericSerializer<IAsset> {
public:
    // Here you can register your own factories and can find
    // factories for the default assets
    static AssetLoaderFactories RegisteredFactories;
    
public:
    // Placeholder implementation that spits out a warning if this factory doesn't implement a serialization
    virtual bool serialize(YAML::Emitter& em, IAsset const* pAsset, std::type_index const& subType) const override;
    
    // Will be asked by the AssetDatabaseLoader if this factory knows
    // the name that was found in the file
    virtual bool knowsAssetLoaderType(std::string const& id) const;
    
    // Will be asked by the AssetDatabase if it was told to serialize itself
    // hence its assets, which it only knows under the typeid
    virtual bool knowsAssetLoaderType(std::type_index const& tI) const;
    
    // Return type ids that should be completed before the type with the passed in
    // id can be loaded
    virtual std::vector<std::string> checkLoadRequirements(std::string const& id) = 0;
    
    // Will be called if this factory knows the asset type
    // Gets some informations to configure the loader
    // @note do not call startLoading(..) here!
    virtual Loader<IAsset>* constructAssetLoader(std::string const& type, std::string const& name,
                                                 YAML::Node const& node, AssetDatabase const& otherAssets)
    {
        // Default implementation will search m_supportedAssetLoader for a corresponding type and
        // call its deposited function pointer
    }
                                                 
    // Typical declaration for a function that creates an asset loader
    typedef Loader<IAsset>* (*CreateAssetLoader_Func)(std::string const&, YAML::Node const&, AssetDatabase const&);
    
protected:
    TypeCollectionF<IAsset, CreateAssetLoader_Func> m_supportedAssetLoader;
};
```

#### Attachment Factory ####
Some things need a factory and a loader, somethings only a loader... Well an *Attachment* needs only a factory. The difference between the loading procedure for an asset and the creation of an attachment is that an attachment is attached to its parent and after that completely on its own. So while an asset is added into a static *AssetDatabase* the attachment hangs itself onto an `Gospel::AdvancedSceneGraphNode` and can modify it during runtime.
```
class AttachmentFactory {
public:
    virtual knowsAttachmentType(std::string const& id) = 0;
    
    // Create the attachment here:
    // YourAttachmentType* pAttachment = owner->addAttachment<YourAttachmentType>(isRenderable);
    virtual bool createAttachment(std::string const& id, Gospel::AdvancedSceneGraphNode* owner,
                                  YAML::Node const& node) = 0;
}
```
Smarty eyes will realize that the attachment needs to have a predefined constructor. This is a standard convention that is needed to avoid a lot of casting and manage the different types. Last one wouldn't be possible with polymorphism (see [typeid operator](https://en.cppreference.com/w/cpp/language/typeid)), so we determined the constructor to take a `Gospel::AdvancedSceneGraphNode` that is its parent

### 2.2.5. Scene Manager Loader ###
#### Start ####
Is started by the user when calling `startLoading(...)` or `startConfigured(...)`.

#### Loading ####
Will start:
- `AssetDatabaseLoader` for every specified *Asset Database* with the `shared-assets` keyword will be started
- `SceneLoader` for the *Loading Scene*, *Initial Scene* and every scene that has `load-on-startup` set to true will be started to.
    - the *Scene Manager* will know the path to every *Scene* that can be loaded later.
    - the *Loading Scene* is not relying on the *Shared Asset Database* but every other *Scene* needs to wait with building its structure until the shared assets are loaded completey

#### Finish ####
`RESULT_READY`:
- when the *Loading Scene* specified by `loading-scene-path` has finished loading sucessfully.
- *Consumer* will be called if one was specified

`BROKEN`:
- ... never Kappa

### 2.2.6. Scene Loader ###
#### Start ####
Started by the `SceneManagerLoader` when it loads the *Initial Scene*, *Loading Scene* or a load on startup *Scene*. Otherwise it may be triggered by the *Scene Manager* when a switch to this scene is desired.

#### Loading ####
An `AssetDatabaseLoader` will be started for every *Asset Database* file specified for this *Scene*. When the assets have been loaded the scene tree will be build and every occured attachment will trigger a request for an existing `AttachmentFactory` for this attachment type, which will then create the attachment during scene build-up.

#### Finish ####
`RESULT_READY`:
- all `AssetDatabaseLoader`s for the *Scene's* *Private Asset Database* have finished loading (successfull or not)
- the scene structure has been build
- *Consumer* will be called if one was specified

`BROKEN`:
- ... never Kappa


### 2.2.7. Asset Database Loader ###
#### Start ####
Start for the *Shared Asset Database* from the `SceneManagerLoader` or for the *Private Asset Database* from the `SceneLoader`.

#### Loading ####
Searches the static `AssetLoaderFactory::RegisteredFactories` attribute for a factory that knows the current asset type. Once it finds one it checks if the required asset types for that loader are finished. If yes it requests an asset loader and call `startLoading(...)`, if not it will queues this asset type for later.

#### Finish ####
`RESULT_READY`:
- all started asset loader have finished loading (successfull or not)

`BROKEN`:
- ... never Kappa

# 3. Workflow #
Once you know the overall structure you can fill it with content. This chapter focuses on how to start a YASS CWEEN query. A more practical approach of how to work with your YASS CWEEN, once you have your YAML files (see [2.1. File Structure](#21-staticfile-structure) for that).

## 3.1. Namespace ##
Every component mentioned during this Wiki is within the `YASS` namespace, except a component's name was preceeded by another namespace like e.g. the `Gospel::AdvancedSceneGraphNode`.

## 3.2. Include Setup ##
To get the YASS CWEEN you need to include it:
```
#include <yass.h>
```
You can make some defines prior to manipulate what is to be included:
- `YASS_STATIC_ONLY` the complete *Loading Structure* is not included and the *Static Structure* is slightly manipulated to compile without the *Loading Structure* ([TODO](https://git.cg.cs.tu-bs.de/Teamprojekte/YASS/issues/3)).
- `YASS_FAST_USE` will include classes that are kinda dirty but can make it faster/easier to begin with YASS
- `YASS_INCLUDE_YAML` will include the yaml-cpp header definitions too

## 3.3. Loading: Preparation ##
You should consider some preparation for the loading, since it can have an influence on loading speed and how you aquire the *Scene Manager*.

### 3.3.1. Memory ###
We pool the memory for the `SceneLoader` and `AssetDatabaseLoader`. Once a *Loader* has finished loading its *Consumer* will free the loader's memory into the pool so it can be reused. So in theory you can set the pool size to one, but it will slow down the loading process a lot since no parallel loading will be done. Default values are:
```
#define DEFAULT_SCENE_LOADER_POOL_SIZE 29
#define DEFAULT_ASSETDB_LOADER_POOL_SIZE 29*2
```

But it is recommended to set it to a more precise size according to your setup:
```
SceneManagerLoader::DefaultSceneLoaderPoolSize = <size_t>;
SceneManagerLoader::DefaultAssetDbLoaderPoolSize = <size_t>;
```
You need to do that before starting the loading process, because the loading process will create the pools with what ever size was set prior.

### 3.3.2. Scene Manager Consumer ###
When you start the loading process you can pass a consumer for the *Scene Manager*, which is basically the main result (see [2.2.3. Consumer](https://git.cg.cs.tu-bs.de/Teamprojekte/YASS/wiki/Home#223-consumer) for details). So you need to implement a *Consumer* that does whatever you want to do with the *Scene Manager* in `consume(..)`.

#### Alternative ####
You could also continously ping/annoy the `SceneManagerLoader` if it is ready and if so acquire the *Scene Manager*:
```
if (pSceneManagerLoader->isResultReady()) {
    pSceneManager = pSceneManagerLoader->getResult();
    // do your thing here...
} else if (pSceneManagerLaoder->isBroken()) {
    // do your error handling...
}
```
But we do **not** consider this a pro gamer move!

#### Fast Use ####
When working within Gospel you can use one of the following defines as the *Consumer*:
```
#define SCENEMGR_CONSUMER_DUMMY_STACK(appPtr) (&(::YASS::StdSceneManagerConsumer(appPtr)))
#define SCENEMGR_CONSUMER_DUMMY_HEAP(appPtr) (new ::YASS::StdSceneManagerConsumer(appPtr))
```
`appPtr` needs to be of type `App*`. The `StdSceneManagerConsumer` will register the *Scene Manager* as an `Gospel::Updateable` to the application.

**Note:** You need to enable *Fast Use* (see [3.2. Include Setup](#32-include-setup)).


## 3.4. Loading: Start ##
From the *Loading Structure* overview you should have learned that the start of the whole loading process is the `SceneManagerLoader`. So that is the only thing you will need to start and all other loading process will be started according to your *Scene Manager* file.
```
YASS::SceneManagerLoader* pSceneManagerLoader = new YASS::SceneManagerLoader;
if (!pSceneManagerLoader->startConfigured(path, app, consumer) {
    // your wonderful error handling...
}
```
Where:
- **path** is the absolute path to your *Scene Manager* file
- **app** is the pointer to the current application of type `App*`
- **consumer** is the pointer to the instance that will consume the *Scene Manager* once it has been finished. Can be one of the *Fast Use* defines.

If **consumer** is nullptr you will need to [ping](#alternative) the `SceneManagerLoader`.

## 3.5. Cleanup ##
You also need to cleanup after yourself. For that every loader needs to implement its `interrupt()` method. After this method was called a loader should not rely on anything except maybe the scenemanager to still exist. To start the cleanup you need to store your *SceneManager* result somewhere and delete it. When working with fast use it could look like this:
```
YASS::StdSceneManagerConsumer* pConsumer = SCENEMGR_CONSUMER_DUMMY_HEAP(&application);
//
// ... start loading and do runtime stuff
//
delete pConsumer->getResult();
YASS::SceneManager::cleanup();
```
This will start the cleanup of all scenes, assets, attachments ...

# 4. Assets #
## 4.1. Expansion ##
In this chapter you will learn how to add a type of asset to YAML. Every top-level name in an *Asset Database* file refers to a specific type of an asset. The basics step to tell YAML about your asset are:
1. Implement an `AssetLoader` for the asset you want to add.
2. Implement an `AssetLoaderFactory` which associates the top-level name read from the YAMl file with the `AssetLoader` that loads this asset type.
3. Push back an instance of this `AssetLoaderFactory` to the static `AssetLoaderFactory::RegisteredFactories` attribute.

## 4.2. Featured ##
Expansion is nice, but we provide some default asset types so that you don't need to work from scratch. Mind that these default assets represent specific types. So they depend on each other and work only with each other and don't know your custom assets. So they can't interact with your asset types, but your asset types can work with them.
You can disable the default assets by defining `YASS_NO_DEFAULT_ASSETS`. Best way to do that is with a compile flag in CMake: `add_definitions("-DYASS_NO_DEFAULT_ASSETS")`   
or since CMake 3.12.4: `add_compile_definitions("YASS_NO_DEFAULT_ASSETS")`.

### 4.2.1. Shaders ###
`shader` contains a **set of shader definitions** according to the following pattern:  
```
<shader name>:
    <shader stage>: "<path to shader file>"
    <...>
    compile-params:
        <shader stage>:
            "<key>": "<value>"
            <...>
        <...>
    render-priority: <string>
```
Replace `shader stage` with one of the following:
- vertex
- fragment
- geometry
- tesselation-control
- tesselation-evaluation
- compute

Under `compile-params` for `key` will be replaced with `value` for the according `shader stage`.  
Valid `render-priorities` are:
- background
- geometry
- transparent-geometry
- overlay
- overlay-2d

Overlay-2D shader will get an orthogonal projection matrix and base view matrix.

### 4.2.2. Materials ###
'material' contains a **set of material definitions** according to the following pattern:
```
<material-name>:
    shader: "<shader-name>"   # obligatory
    gl-options:
        <option>: <value>     # optional
        <...>
    uniforms:
        <type>:
            <name>: <value>   # optional
```
Every material uses some kind of shader progam which is defined by the Shader Asset (see [4.2.1.](#421-shaders)). Available OpenGL options are:
- .... TODO

Under `uniforms` the uniform with the according name and type will be set to `value` before receiving the draw call.

### 4.2.3. Meshes ###
'mesh' contains a **set of mesh definitions** according to the following pattern:
```
<mesh-name>: "<.obj/.blend>"
```
Will create a `Gospel::OGLObject` for every object defined within the .obj file and split each into multiple submeshes if it has different materials per face. It also computes tangents and bitangents. If the file is loaded the first time it will dump a binary file named `<file-name>.blob`, which will be loaded the next time. That way the loadtime can be reduced to a fraction of the normal loadtime.

### 4.2.4. Fonts ###
`font` contains a **set of font definitions** according to the following pattern:
```
<font-name>:
    path: <string>         # obligatory
    resolution: [int, int] # optional, defaults to: [100, 100]
    charset: "<string>"    # optional, defaults to: standard
```
or the short variant:
```
<font-name>: <string>      # just the path
```
The short variant uses the default values for the non-defined parameters.
- `path`: string describing the relative path to the font file; internally FreeType is used so consult FreeType for supported font formats (some are TTF, WOFF, CFF and OpenTypeFonts).
- `resolution`: a list where the x is the pixel width and y the pixel height; note that big resolution create big font texture and can clutter your GPU.
- `charset`: predefined keywords standard and reduced; check FontLoader.h for information about what characters are contained. Use FontLoader::addCharSet(name, chars) to add your own ones and reference them inside your YAML.

### 4.2.5. Animations ###
[[deprecated]]
`animation` contains a **set of animation definitions** according to the following pattern:
```
"<animation name>":
    channels: ["<target>/<type>", <...>]
    interpolation: "<interpolation style>"
    length: "<duration in seconds>"
    frames:
        <timestamp in secs>:
            "<channel>": <value>
```
Channel types may be any of `translation` (3d vector), `rotation` (quaternion as 4d vector), `scale` (3d vector) or `visible` (boolean). Currently, interpolation styles are `none` (jump), `linear` (duh) and sine (smooooth) are supported.  
An animation **must have** a frame at times `0`and `<length>` with values for all registered channels. Otherwise, frames are not required to define a value for every channel.

# 5. Attachments #

## 5.1. Expansion ##
First what is an *Attachment*:  
An *Attachment* itself can be literally anything and is attached to its *Scene Node* called the *Owner*, hence the name.
In code:  
The *Owner* is represented by the `Gospel::AdvancedSceneGraphNode` class; in code we also stuck to the convention seeing the *Owner* as the `parent`, you can see these two as equivalent during this chapter. Moreover every *Attachment* type needs to be a subclass of `Gospel::IAttachment` and will be created with the following constructor:
```
IAttachment(Gospel::AdvancedSceneGraphNode* parent) : m_pParent(parent) {}
```
The `m_pParent` member is private, but you can get it via `getParent()`. The instantiation is done by the *Owner* via calling the following templated method:
```
template<typename T>
T* Gospel::AdvancedSceneGraphNode::addAttachment() {
    T* ia = new T(this);
    m_attachments[typeid(T)] = ia;
    return ia;
}
```
`addAttachment` does take care of the instantiation, passes itself as the *Owner* to the attachment and handles type management. An example for an attachment creation would look like this:
```
CameraDolly* dolly = owner->addAttachment<CameraDolly>();
dolly->setActive(node["active"].as<bool>(true));
```
This is the creation of the [camera dolly](#525-camera-dolly) that is featured within the default attachments.  

Now lets get to the where of the creation; from where will you get the *Owner*. The *Scene Loader* will search the static `AttachmentFactories::RegisteredFactories` attribute for a factory that says it knows the current attachment id. So you have to implement an `AttachmentFactory`. See [2.2.4. Factories](#224-factories) for more details on what is to implement, but your attachment creation should take place in `createAttachment(...)` which is getting the owner of the attachment and the YAML node so you can read in whatever details you need for the attachment. Every `AttachmentFactory` can know more than just one attachment type, which is why `createAttachment(...)` does also get the id.  
So once you have your own `AttachmentFactory` that creates your own *Attachment*, it is time to register this factory:
```
AttachmentFactory::RegisteredFactories.push_back(new YourAttachmentFactory);
```
Now every time the id of your attachment type is found within a scene file your factory will say: "Hey, I know that type!" and `createAttachment(...)` will be called.

## 5.2. Core ##
*Core Attachments* are implemented for rendering on the Dome with a LinearRenderer in full support with gui and the console. You can disable these, but keep in my mind that all basic implementation to render a scene will be lost.  
To disable the *Core Attachments* `YASS_NO_CORE_ATTACHMENTS` needs to be defined. Best way to do that is with a compiler flag in CMake:  
Before 3.12.4:  
`add_definitions("-DYASS_NO_CORE_ATTACHMENTS")`
Since CMake 3.12.4:  
`add_compile_definitions("YASS_NO_CORE_ATTACHMENTS")`

### 5.2.1. Renderable ###

### 5.2.2. Relative Transform ###
Applies a transform relativ to the scene node's parent. Properties:
- 'translation: [x,y,z]' where x,y,z describe the offset to the parent
- 'rotation' describes the rotation of the scene node. The rotation excepts multiple values:
    - Euler angles: if delivered a sequence of 3 entries, each entry represents the rotation around its axis in degrees
    - Quaternion: if delivered a sequence of 4 entries, these will be interpreted as a quaternion: [w, x, y, z]. These entries can also be described as a map like 'w: <w>' for each entry.
- 'scale: [x,y,z]' additional scale.


## 5.3. Featured ##
YASS features some default *Attachments* for general use cases. You can disable these by defining `YASS_NO_DEFAULT_ATTACHMENTS`. Best way to do that is with a compiler flag in CMake: `add_definitions("-DYASS_NO_DEFAULT_ATTACHMENTS")` or since CMake 3.12.4: `add_compile_definitions("YASS_NO_DEFAULT_ATTACHMENTS")`.

### 5.3.1. Area Trigger ###

### 5.3.2. Audio ###

### 5.3.3. Audio Cycler ###

### 5.3.4. Debug Details ###

### 5.3.5. Camera Dolly ###
The camera will stick to whatever *Scene Node* has the camera dolly attached to it.
```
attachments: 
    camera-dolly:
        active: <bool> # defaults to true
    <...>
```

### 5.3.6. Light Source ###

### 5.2.7. Navmesh ###

### 5.2.8. Navmesh Agent ###

### 5.2.9. Screen Fade ###

## 5.4. Text ##
### 5.4.1. Text ###
Defines text that is positioned within the owner's space and can be defined like the following:
```
attachments:
    text:
        font: <string>               # obligatory
        material: <string>           # obligatory
        text: <string>               # obligatory
        texture-bind-name: <name>    # optional, defaults to: "tex_"<font-name>
        space-width: <float>         # optional, defaults to: max letter width of font
        letter-spacing: <float>      # optional, defaults to: 0.0f
        line-spacing: <float>        # optional, defaults to: 0.0f
        scale: <float>               # optional, defaults to: 10.0f
        render-2d: <bool>            # optional, defaults to: false
        cursor: <bool>               # optional, defaults to: false
        wrapping: [<float>, <float>] # optional, defaults to: [-1.0f, -1.0f], meaning no wrapping
        dynamic: <bool>              # optional, defaults to: false
```
- `font`: the name of the font asset that this text should use (see [4.2.4](#424-fonts)).
- `material`: shader program definitions to use (see [4.2.2.](#422-materials)). Note: If you want to render 2d set the render priority of the according shader to `overlay-2d`.
- `text`: String describing the text you want to render; for new lines type "\n"
- `texture-bind-name': the name of the uniform under which the font texture should be bound to
- `space-width`: distance made for every space
- 'letter-spacing`: additional distance to the bearing between characters: 1 means max letter width.
- `line-spacing`: additional distance between lines
- `scale`: scaling factor that is applied when rendering
- `render-2d`: If set to true the text will use only the x and y position of the owner
- `cursor`: If set to true the cursor methods are enabled
- `wrapping`: the amount of world space for width and height, negative ones mean no wrapping for that one. Make sure that horizontal wrapping values need to allow always one character: bigger than the max letter width times the scale, and vertical wrapping values bigger than the scale.
- `dynamic`: If set to true no static mesh will be created for the text and every character will be rendered on its own -> slow rendering process but immediate rendering of the text. If set to false, the text is first rendered dynamically and once the static mesh has been builded statically.

### 5.4.2. Cursor ###


# 6. Input #
## 6.1. Generic Input Provider ##
## 6.2. YAML Input ##
You can setup some aliases within your *SceneManager* file:
```
inputs:
    your-key-alias:
        keycodes: <int> or [<int>, ...]  # must be at least one valid glfw keycode
        require: "<any/all>"             # optional, defaults to any
        on-event: "[<KeyState>, ...]"    # optional, list of key states on which an event is triggered: "event://input#your-key-alias?key-state"
```
*any* means that only one of the defined keycodes needs to be hit, so that *your-key-alias* is hit, and *all* means that all defined keycodes need to be hit in order for *your-key-alias* to get the state hit. So *any* is a max operation over the defined key states and *all* a min operation.


# 7. Scripted Interactions #
Before we can fully understand the *Scripted Interactions* we need to look into the tool they are using: *Messages*. After this the declaration of the *Scripted Interaction* will be easy and to wrap things up there will be an example.
## 7.1. The Message ##
Within the YAMLs a message is basically a string that will be internally parsed into four substrings:
```
context://objectId#attachmentId?yourmessage
```
**Constraints:** The order of the delimiter must be ensured:
1. `://`: postfix for the context
2. `#`:   prefix for the attachment id
3. `?`:   prefix for the message

### 7.1.1. Event Context ###
The event context is mainly meant as a trigger for the *Scripted Interactions*. Since we don't want to check if the event fired is one from YASS itself, it is possible to fire your own events. But we do not recommend that, since events will always be send to everything within the scene (Scripted Interactions, Scene Tree).

**Predefined events:**
- `event://input#input-alias?key-state` for every key-state that was set as `on-event` for the input-alias
- `event://?sceneActivate`
- `event://?sceneDeactivate`

### 7.1.2. Scene Context ###
The scene context can be used to directly send commands to objects and/or their attachments of the active scene.
- **objectId** can be an objects name of the parental scene or empty
- **attachmentId** can be a name to which attachments of `objectId` can decide if they are meant
- **yourmessage** the message that will be send to all resulting attachments of **objectId** and **attachmentId**

**Predefined commands:**
- `scene://glOptions#wireframe?toggle`: Toggles the wireframe

**Duplicate use:**
It should be avoided to create an object with the same name as any of the predefined objects (like glOptions) within your scene. Otherwise the message will be interpreted by the object itself and the according predefined scene-object.

### 7.1.3. Scene Manager Context ###
This context cannot at all be expanded by yourself. It exists to make options above the scene context visible, so that it is not needed to write an attachment for simple scene manager operations like scene switching:

- `scenemanager://switcher?scene-name`           can be defined in the script and will switch to *scene-name* if a scene was defined for that name in the *SceneManager* file.
- `scenemanager://switcher#prepare?scene-name`   stores the *scene-name* so you can switch to it later
- `scenemanager://switcher?execute`              switches to whatever scene was last prepared

## 7.2. Declaration ##
A *Scripted Interaction* can be declared like the following within the *Scene* YAML:
```
scripted-interactions:
    your-interaction:
        triggered-by:
            - "<your-message>"      # A valid message, should be within the event context
            ...
        script:
            - "<your-message>"      # A valid message, should be within the scene or scenemanager context
            ...
```
If one of the trigger-messages was fired every script-message will be send.

## 7.3. Examples ##
#### Scene Switching Example ####
Let's say you want to switch to a scene with the name "TakeMe" and have the following input defined in the *SceneManager* file:
```
inputs:
    scene-switch:
        keycodes: 294 # f5
```
The following scripted interaction will allow you to switch from the scene where you put it to "TakeMe":
```
scripted-interactions:
    scene-switch:
        triggered-by: "event://input#scene-switch?HIT"
        script: "scenemanager://switcher?TakeMe"
```

# 8. Console #
## 8.1. Expansion ##

## 8.2. Featured Commands ##