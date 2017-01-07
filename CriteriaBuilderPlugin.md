  Adds "builder-style" to the generated XXXExample classes. Thus inner XXXExample.Criteria class will become an
  additional "example()" method the returns the example instance itself. <br/> Example configuration:<br/>
  <pre>
  &lt;generatorConfiguration&gt;
   &lt;context ...&gt;
 
       <plugin type="net.sourceforge.jweb.mybatis.generator.plugins.CriteriaBuilderPlugin"/>
       ...
 
   &lt;/context&gt;
  &lt;/generatorConfiguration&gt;
  </pre>
