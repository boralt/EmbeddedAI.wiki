Install by cloning this repository.

CMAKE build scripts are available. <br>
VisualStudio project files are in ./win directory.<br>

To use with your embedded project you will need to copy src and libs/json directory. The dependency on libs/json can be compiled out in future releases

./cgi directory contains source file of Web Server Gateway interface for EmbeddedAI engine. It can be used to inject
json-based models and commands and receive back results of AI runs.

./test1 directory contains various googletest based test and sample files.
  