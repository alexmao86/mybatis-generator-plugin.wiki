  Adds "Builder" as inner-class to the generated model class. <br/> Using builder's fluent interface model objects can
  be created in more efficient and intuitive way. <br/><br/> Example configuration:<br/> <tt>
  <pre>
  &lt;generatorConfiguration&gt;
   &lt;context ...&gt;
 
       &lt;plugin type="net.sourceforge.jweb.mybatis.generator.plugins.ModelBuilderPlugin"/&gt;
       ...
 
   &lt;/context&gt;
  &lt;/generatorConfiguration&gt;
  </pre>
  </tt> <br/><br/> Alternative you can specify custom class name for the generated builder class and exclude specific
  classes from generation process using regular expression.<br/> <tt>
  <pre>
  &lt;generatorConfiguration&gt;
   &lt;context ...&gt;
 
       &lt;plugin type="net.sourceforge.jweb.mybatis.generator.plugins.ModelBuilderPlugin"&gt;
           &lt;property name="builderClassName" value="MyBuilder" /&gt;
           &lt;property name="excludeClassNamesRegexp" value="com.mycompany.*My.*Class" /&gt;
       &lt;plugin&gt;
       ...
 
   &lt;/context&gt;
  &lt;/generatorConfiguration&gt;
  </pre>
  </tt> <br/> Properties:<br/> <ul> <li><strong>builderClassName</strong> (optional) : the name of the method to
  generate. Default: <strong>Builder</strong></li> <li><strong>excludeClassNamesRegexp</strong> (optional):
  classes to exclude from generation as regular expression. Default: none</li> </ul>
 