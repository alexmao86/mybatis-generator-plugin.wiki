  Decorates existing mapper methods.<br/> Example configuration:<br/> <tt>
  <pre>
  &lt;generatorConfiguration&gt;
   &lt;context ...&gt;
 
       <plugin type="net.sourceforge.jweb.mybatis.generator.plugins.MapperDecoratorPlugin">
           <property name="methodToDecorate" value="selectByExample"/>
           <property name="methodToGenerate" value="selectByExampleDecorated"/>
           <property name="sql" value="select * from (#{methodToDecorate}) x where x.a = ${a} and x.b = ${b}"/>
           <property name="excludeClassNamesRegexp" value="com.*Blog"/>
           <property name="a" value="long"/>
           <property name="b" value="long"/>
       </plugin>
   </context>
  </generatorConfiguration>
 
  </pre>
  </tt> <br/> Properties:<br/> <ul> <li><strong>methodToDecorate</strong> (required) : the name of the mapper method to
  decorate.</li> <li><strong>methodToGenerate</strong> (required) : the name of the new mapper method to generate.</li>
  <li><strong>excludeClassNamesRegexp</strong> (optional): classes to exclude from generation as regular expression.
  Default: none</li> <li><strong>sql</strong> (required) : is an sql statement to use in the new method</li>
  <li>(Optional) Any number of property definitions <tt>&lt;property name="propName" value="propType"/&gt;</tt>
  describing new properties to add to the corresponding XXXExample class</li> </ul>
 