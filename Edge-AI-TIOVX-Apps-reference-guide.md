Edge AI TIOVX Apps demonstrates an interplay of [TIOVX](https://software-dl.ti.com/jacinto7/esd/processor-sdk-rtos-jacinto7/latest/exports/docs/tiovx/docs/user_guide/index.html) kernels and V4L2 elements to define typical capture/decode-inference-display/encode pipelines with <b>zero buffer copies</b> between the processing elements. Using intuitive user config YAML files, the application launches intricate dataflows with multiple cameras and deep-learning network instances at ease. It provides a seamless access to the device's underlying vision and deep-learning accelerators and stiches multiple processing elements concurrently to maintain high-throughput, real-time performance needs.

Edge AI TIOVX Apps imagines a new way of writing an OpenVX application by incorporating some of the best concepts from Gstreamer. It makes it simpler to connect compatible nodes, exchange input/output data via Pads, automatically create and manage shared buffer pools and provide a structured way of connecting custom processing blocks as Modules. 

Introducing you to some of the concepts below,

1. [Graph Object](#graph_obj)
2. [Node Object](#node_obj)
3. [Pads](#pads)
4. [Buffers and Buffer pools](#buffers)
5. [Modules](#modules)

![image](https://github.com/TexasInstruments/edgeai-tiovx-apps/assets/87991069/f83cc44f-6adc-47e4-9d95-63bdf646f439)

<a name="graph_obj"></a>
Graph Object
------------
[Graph object](https://texasinstruments.github.io/edgeai-tiovx-apps/struct__GraphObj.html) is a wrapper around OpenVX Graph. Along with OpenVX graph it also stores additional information like list of nodes in the graph, graph parameter indexes, OpenVX context etc...

<a name="node_obj"></a>
Node Object
------------
[Node object](https://texasinstruments.github.io/edgeai-tiovx-apps/struct__NodeObj.html) is a wrapper around OpenVX node. Along with OpenVX Node it will have a <b>sink-pad</b> for each input and <b>source-pad</b> for each output. Two node objects are connected via [Pads](https://texasinstruments.github.io/edgeai-tiovx-apps/struct__Pad.html).

<a name="pads"></a>
Pads
----
Pads represents the input/output to a node. There are two types of pads,

* *sink-pad* - for input parameter
* *source-pad* - for output parameter

Pad manages things like node parameter index, data objects for corresponding node parameter, number of channels etc. A *source-pad* can be linked to a *sink-pad* to connect two nodes or left floating to expose them as graph parameter

<a name="buffers"></a>
Buffers and Buffer pools
------------------------
Application need to enqueue/dequeue buffers for all the pads exposed as graph parameter. To make this easier, a pool of buffers are allocated for all floating pads. Application can acquire buffers form buffer pools and use it and release it back when done

<a name="modules"></a>
Modules
-------
Each module is a wrapper around an OpenVX kernel, which encapsulates the code for

1. Creating data objects for inputs and outputs
2. Initialize Pads based on number of inputs and outputs
3. Create the OpenVX node

And exposes a simple config data structure for user

TEE Module
----------
One source pad can only connect to one sink pad. One node output cannot be give to multiple inputs because of this limitation. To enable this we have introduced a special module called TEE, which can replicated a input source pad into n number of source pads like depicted below

![image](https://github.com/TexasInstruments/edgeai-tiovx-apps/assets/87991069/6d940a7d-d4ca-4e57-bb44-da52c4e34037)

Application Flow
----------------
Below figure depicts the code flow of an OpenVX application written using this layer
![image](https://github.com/TexasInstruments/edgeai-tiovx-apps/assets/87991069/f946fd7f-c1bc-4a44-9806-debf9950e7d3)

Non TIOVX Modules
-----------------

We also support some non OpenVX modules for interacting with frameworks like V4L2, DRM optimally using DMABuf feature of Linux. Below figure depicts the interaction between a OpenVX graph and V4L2 framework via buffers

![image](https://github.com/TexasInstruments/edgeai-tiovx-apps/assets/87991069/0ee97c3a-585d-489e-86c8-2369bc374e9d)

Core APIs
---------
Documentation of APIs exposed to users by this layer can be found in [Edge AI TIOVX Apps API docs](https://texasinstruments.github.io/edgeai-tiovx-apps/group__tiovx__modules.html)

Directory Structure
-------------------
```
.
├── apps
│       Contains OpenVX based deep learning applications with different input and output options
│       like  V4L2 capture, TIOVX capture, h264 decode etc.. to display, encode to file etc..
├── cmake
│       Build files
├── configs
│       YAML based config file for apps
│       Refer to template config file for details on how to modify or write new configs
├── modules
│       A thin framework to abstract some OpenVX things to make the application code
│       simpler. These modules can directly be used to write custom pipelines. 
├── tests
│       Some simple tests for modules that also servers as examples on how to use
│       modules to write custom pipelines
└── utils
        Some utility functions used by apps and modules
```


Steps to compile
----------------
1. Building on the target

    ```console
    root@j7-evm:/opt# cd edgeai-tiovx-apps
    root@j7-evm:/opt/edgeai-tiovx-apps# export SOC=(j721e or j721s2 or j784s4 or j722s or am62a)
    root@j7-evm:/opt/edgeai-tiovx-apps# mkdir build
    root@j7-evm:/opt/edgeai-tiovx-apps# cd build
    root@j7-evm:/opt/edgeai-tiovx-apps/build# cmake ..
    root@j7-evm:/opt/edgeai-tiovx-apps/build# make -j2
    ```

2. Please use [Edge AI App Stack](https://github.com/TexasInstruments/edgeai-app-stack) for cross compilation

Steps to run
------------
1. Go to edgeai-tiovx-apps directory on target under /opt

    ```console
    root@j7-evm:/opt# cd edgeai-tiovx-apps
    ```

2. Run the app

    ```console
    root@j7-evm:/opt/edgeai-tiovx-apps# ./bin/Release/edgeai-tiovx-apps-main configs/linux/object_detection.yaml
    ```

Features Supported
------------------
* RTOS Capture Display
* V4L2 Capture, decode, encode
* Linux Display using DRM
* End to End multi-channel AI pipelines
* SDE and DOF pipelines
* OpenMAX integration for codec on QNX

Upcoming Features
-----------------

* Support for multi graph execution
* OpenGL integration for GPU
