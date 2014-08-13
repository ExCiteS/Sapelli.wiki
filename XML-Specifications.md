Decision trees, or conditional constructs in general, are built by nesting XML nodes, where the outermost node represents the first decision that must be made. Users navigate the decision space by repeatedly selecting a child node until they reach a leaf node, which represents a final selected value. This hierarchic description makes the structure of the decision space immediately apparent by looking at the XML code. In order to avoid repetition, "jumps" to another branch of the same decision tree are supported. Capturing of photos, audio recordings and location (with GPS coordinates) can easily be enabled by adding the corresponding XML tag.

<img src="https://raw.githubusercontent.com/ExCiteS/Sapelli/master/Documentation/XML%20format/XML%20diagram.png"  width="400px" align="right"/>

### XML Reference

[&lt;SapelliCollectorProject&gt;](#SapelliCollectorProject)<br/><br/>
[&lt;Configuration&gt;](#Configuration)<br/>
[&lt;Logging&gt;](#Logging)<br/>
[&lt;Transmission&gt;](#Transmission)<br/>
[&lt;DropboxUpload&gt;](#DropboxUpload)<br/>
[&lt;HTTPUpload&gt;](#HTTPUpload)<br/>
[&lt;SMSUpload&gt;](#SMSUpload)<br/>
[&lt;Encryption&gt;](#Encryption)<br/><br/>
[&lt;Form&gt;](#Form)<br/>
[&lt;Page&gt;](#Page)<br/>
[&lt;Choice&gt;](#Choice)<br/>
[&lt;Location&gt;](#Location)<br/>
[&lt;Orientation&gt;](#Orientation)<br/>
[&lt;Audio&gt;](#Audio)<br/>
[&lt;Photo&gt;](#Photo)<br/>
[&lt;Button&gt;](#Button)<br/>
[&lt;Label&gt;](#Label)<br/>
[&lt;Text&gt;](#Text)<br/>
[&lt;Check&gt;](#Check)<br/>
[&lt;List&gt;](#List)<br/>
[&lt;Multilist&gt;](#Multilist)<br/>
[&lt;Item&gt;](#Item)<br/>

<br/><br/><br/><br/><br/><br/><br/>


<a name="SapelliCollectorProject"></a>
### &lt;SapelliCollectorProject&gt;

| Attribute  | Required | Values                     | Default Value |
| -----------|----------| -------------------------- |---------------|
| id         | Yes      | Unsigned Integers (24 bit) | n/a           |
| name       | Yes      | Any String                 | n/a           |
| format     | No       | Unsigned Integers          | 2             |
| variant    | No       | Any String                 | Null          |
| version    | No       | Any String                 | 0             |
| startForm  | No       | Any String (id of a Form)  | (first form)  |


<a name="Form"></a>
### &lt;Form&gt;

<a name=""></a>
### &lt;Choice&gt; 