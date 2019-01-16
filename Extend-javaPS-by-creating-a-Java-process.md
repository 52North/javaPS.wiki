# Create a new process using Java annotations

The easiest way to create a new process is to write a Java class and use annotations to specify information like id, title, version and inputs/outputs of the process.
Tasks like the creation of the !ProcessDescription and the (un-)marshalling of inputs and outputs are done by the framework.

The base class !AbstractAnnotatedAlgorithm introduces an annotation mechanism, the available annotations are described in the following.
 
## The @Algorithm annotation

With this annotation you can specify some base elements of your algorithm, like the version, title and abstract.

````
@Algorithm(version = "1.0.0", abstrakt="This algorithm creates a buffers around a JTS geometry using the build-in buffer-method.")
public class JTSBufferAlgorithm extends AbstractAnnotatedAlgorithm {
````

The following are the supported parameters:

* String identifier() default ""; the algorithm identifier, if not specified, the fully qualified class name is used
* String title() default ""; the algorithm title
* String abstrakt() default ""; the abstract of this algorithm, 'abstract' is java reserved keyword
* String version(); the version for internal use (you can currently not request a specific algorithm version)
* boolean storeSupported() default true; specifies, whether the results can be stored in the !WPS database
* boolean statusSupported() default true; specifies, whether the status of the algorithm can be queried

## The @LiteralDataInput annotation

With this annotation you can specify literal inputs of your algorithm, e.g. Strings or integers:

````
@LiteralDataInput(identifier="endCapStyle", abstrakt="CAP_ROUND = 1, CAP_FLAT = 2, CAP_SQUARE = 3", allowedValues={"1","2","3"}, defaultValue = ""+ BufferParameters.CAP_ROUND, minOccurs=0)
public void setEndCapStyle(int endCapStyle) {
 this.endCapStyle = endCapStyle;
}
````

The following are the supported parameters:

String identifier(); identifier of the input
* String title() default ""; title of the input
* String abstrakt() default ""; abstract of the input 'abstract' is java reserved keyword
* int minOccurs() default 1; specifies, whether this input is mandatory (1) or not (0)
* int maxOccurs() default 1; specifies the maximum number of occurrences of this input 
* String defaultValue() default ""; specifies the default value of this input
* String[] allowedValues() default {}; specifies the allowed values of this input
* Class <? extends !LiteralType> binding() default !LiteralType.class; specifies the class of this input. The class must implement !LiteralType. If not specified, the class is resolved automatically

## The @ComplexDataInput annotation

With this annotation you can specify complex inputs of your algorithm, e.g. GeoTools !FeatureCollections or raster images:

````
@ComplexDataInput(identifier = "data", binding = JTSGeometryBinding.class, minOccurs=1)
public void setData(Geometry data) {
this.data = data;
}
````

The parameters are basically the same as those of literal data, however, no default or allowed values can be specified. Two more differences:

int maximumMegaBytes() default 0; this can be specified to restrict the size of the complex data
* Class <? extends !ComplexData> binding(); specifies the class of this input. if not specified. The class must implement !ComplexData<>.

## The @ComplexDataOutput annotation

With this annotation, you can specify complex data outputs of your algorithm:

@ComplexDataOutput(identifier = "result", binding = JTSGeometryBinding.class)
public Geometry getResult() {
 return result;
}

The parameters are the same as those of complex input, however, maximum MB and min/max-occurs can not be specified.

## The @LiteralDataOutput annotation

With this annotation, you can specify literal output of your algorithm:

````
@LiteralDataOutput(identifier = "output")
public String getOutput() {
 return this.output;
}
````

Parameters are the same as those of complex data output, except the class must be implementing !ILiteralData. If not specified, it will be automatically resolved.

## The @Execute annotation

This annotation is used to mark the run-method of the algorithm. It has no further parameters.

````
@Execute
public void runAlgorithm() {
 result = data.buffer(distance, quadrantSegments, endCapStyle);
}
````

In the run-method you can directly access the input parameters of the algorithm and allocate values for the output parameters.

You can also directly update messages that will be displayed if the client pulls the status of the process. Simply add calls to

````
this.update(Object state);
````

anywhere in the run-method.

The following example shows a simple process that uses all three kinds of inputs, complex, literal, and boundingbox data.

````
/*
 * Copyright 2018 52°North Initiative for Geospatial Open Source
 * Software GmbH
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *    http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */
package org.n52.wps.echoprocess;

import java.util.List;

import org.apache.xmlbeans.XmlObject;
import org.n52.javaps.algorithm.annotation.Algorithm;
import org.n52.javaps.algorithm.annotation.BoundingBoxInput;
import org.n52.javaps.algorithm.annotation.BoundingBoxOutput;
import org.n52.javaps.algorithm.annotation.ComplexInput;
import org.n52.javaps.algorithm.annotation.ComplexOutput;
import org.n52.javaps.algorithm.annotation.Execute;
import org.n52.javaps.algorithm.annotation.LiteralInput;
import org.n52.javaps.algorithm.annotation.LiteralOutput;
import org.n52.javaps.io.data.binding.complex.GenericXMLDataBinding;
import org.n52.shetland.ogc.ows.OwsBoundingBox;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

@Algorithm(version = "1.0.0", abstrakt = "This process returns its inputs", identifier = "Echoprocess", title= "Echoprocess", statusSupported = true, storeSupported = true)
public class EchoProcess {

    private static final Logger log = LoggerFactory.getLogger(EchoProcess.class);

    private List<XmlObject> complexInput;
    private List<String> literalInput;

    private XmlObject complexOutput;
    private String literalOutput;

    private OwsBoundingBox boundingboxInput;
    private OwsBoundingBox boundingboxOutput;

    @Execute
    public void echo() {
        log.debug("Running echo process");

        if (literalInput != null && literalInput.size() > 0){
            literalOutput = literalInput.get(0);
        } else{
            log.debug("No literal input");
        }

        if (complexInput != null && complexInput.size() > 0){
            complexOutput = complexInput.get(0);
        } else{
            log.debug("No complex input");
        }

        this.boundingboxOutput = boundingboxInput;

        log.debug("Finished echo process, literal output is '{}', complex output is : {}", literalOutput, complexOutput);
    }

    @LiteralOutput(identifier = "literalOutput")
    public String getLiteralOutput() {
        return literalOutput;
    }

    @LiteralInput(identifier = "literalInput", maxOccurs = 1)
    public void setLiteralInput(List<String> literalInput) {
        this.literalInput = literalInput;
    }

    @BoundingBoxInput(defaultCRSString="EPSG:4326", identifier = "boundingboxInput")
    public void setBoundingBox(OwsBoundingBox data){
        this.boundingboxInput = data;
    }

    @BoundingBoxOutput(defaultCRSString="EPSG:4326", identifier = "boundingboxOutput")
    public OwsBoundingBox getBoundingBox(){
        return this.boundingboxOutput;
    }

    @ComplexOutput(identifier="complexOutput", binding=GenericXMLDataBinding.class)
    public XmlObject getComplexOutput() {
        return complexOutput;
    }

    @ComplexInput(identifier="complexInput", binding=GenericXMLDataBinding.class)
    public void setComplexInput(List<XmlObject> complexInput) {
        this.complexInput = complexInput;
    }

}
````