# TraSMAPI-Aimsun

This is a [TraSMAPI](https://github.com/STEMS-group/trasmapi) specialisation for [Aimsun simulator](https://www.aimsun.com/).

**TraSMAPI** is a generic API used as bridge for microscopic traffic simulators [(what is a microscopic simulator?)](https://github.com/STEMS-group/trasmapi/wiki/Simulation-Models) that allows real-time communication between agents in the urban traffic context (such as vehicles, traffic lights and pedestrians) and the environment created by  various simulators. This tool was developed at LIACC (Artificial Intelligence and Computer Science Laboratory), University of Porto.

**Aimsun** is a traffic modelling software that allows you to model anything from a single bus lane to an entire region. With thousands of licensed users in government agencies, consultancies and universities all over the world, Aimsun stands out for the exceptionally high speed of its simulations and for fusing travel demand modelling, static and dynamic traffic assignment with mesoscopic, microscopic and hybrid simulation.

# Table of Contents		
	
* [Usage](#usage)		
* [Contributing](#contributing)		
* [Published papers](#published-papers)		
* [License](#license)		


# Usage
**TraSMAPI** is written in Java. To use this extension you first need to include [TraSMAPI](https://github.com/STEMS-group/trasmapi) into your project. That can simply be done by creating a _trasmapi_ package and by cloning the _genApi_ folder into there. Then, you have to include in that same _trasmapi_ package the _aimsun_ folder that is in this repository.

To perform the communication between TraSMAPI and Aimsun, it is necessary to implement a dedicated communication module in TraSMAPI which interconnects with the Aimsun’s API module (Figure 1). The Aimsun API module is placed, in the functional point of view, between the Aimsun simulator and the TraSMAPI.

<p align="center">
   <img src="https://raw.githubusercontent.com/STEMS-group/trasmapi-aimsun/master/img/communication_protocol.png" alt="trasmapi" />
</p>
<p align="center"><b>Figure 1:</b> Communication protocol</p>

There are two types of communication processes that will be focused:
* between the Aimsun simulator and the Aimsun API module, provided by the Aimsun environment;
* between the Aimsun API module and the TraSMAPI, implemented by the user.

Every simulation step, Aimsun traffic simulator communicates with our algorithm trough the communication protocol.

## Aimsun Environment

The Aimsun’s API Module allows the interface of almost any external application that may need access to some internal data of Aimsun during simulation run time since it has direct access to the simulation functions.
The interaction between Aimsun simulator and its API module is performed by a set of functions provided by an interface of Aimsun. This set of functions allows the Aimsun’s API module to obtain information from the simulation model and modify the simulation state. Moreover, the external application must connect and establish a communication process with the API to take advantage of these functionalities. It is not possible to create new functions. However you can try to contact simulator support (suport@aimsun.com) and describe your problem, if they get interested they can include the new function in the next simulator version. The functions available depend of the Aimsun simulator version.

The Aimsun API module gives, to the user, the possibility of choose between two programming languages:  C/C++ or Python. We used the C/C++ programming language to create an Aimsun API Extension. The C++ Aimsun API Extension (in _apiAIMSUN__ folder) is a dynamic library that contains the desired code that will interact with the Aimsun. This folder includes by default some files as following:

* 5 header files (AKIProxie.h, CIProxie.h, ANGConProxie.h, AAPI_Util.h);
* 1 library (angext.lib);
* 2 samples files (AAPI.h, AAPI.cxx).



```java
```

# Contributing

We appreciate any help you could give by improving our code, documention, or by simpling [creating an issue](https://github.com/STEMS-group/trasmapi-aimsun/issues). If you wish you can contact us at stems.group@gmail.com

## Submitting a Pull Request
1. Fork it.
2. Create a branch (`git checkout -b my_trasmapi`)
3. Commit your changes (`git commit -am "Added message type"`)
4. Push to the branch (`git push origin my_trasmapi`)
5. Open a [Pull Request](https://github.com/STEMS-group/trasmapi-aimsun/pulls)
6. Enjoy a refreshing Diet Coke and wait

# Published papers
* [Vilarinho, C., Soares, G., Macedo, J., Tavares, J. P. & Rossetti, R. J. F. 2013. Capability-Enhanced AIMSUN with Real-Time Signal Timing Control. Procedia - Social and Behavioral Sciences, EWGT2013 – 16th Meeting of the EURO Working Group on Transportation, 262-221.](https://paginas.fe.up.pt/~niadr/PUBLICATIONS/2013/EWGT2013_AIMSUN.pdf)
* [Vilarinho, C. & Tavares, J. P. 2014. Real-time traffic signal settings at an isolated signal control intersection Transportation Research Procedia (TRPRO264)](https://www.researchgate.net/publication/275529329_Real-time_Traffic_Signal_Settings_at_an_Isolated_Signal_Control_Intersection)
* [Vilarinho, C., Tavares, J. P. & Rossetti, R. J. 2015. A Conceptual MAS Model for Real-Time Traffic Control. Progress in Artificial Intelligence. Springer.](http://link.springer.com/chapter/10.1007%2F978-3-319-23485-4_17)


# License
Copyright 2016 STEMS-group

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.