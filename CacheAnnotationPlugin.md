  Provides caching support to the mybatis generator by adding @CacheNamespace annotation to the generated mapper
 interface.<br>
 <p/>
 Example configuration:<br/>
 <tt><pre>
 &lt;generatorConfiguration&gt;
   &lt;context ...&gt;
  <p/>
       &lt;plugin type="net.sourceforge.jweb.mybatis.generator.plugins.CacheAnnotationPlugin"&gt;
           &lt;property name=".*FooMapper"
                      value="implementation=org.mybatis.caches.ehcache.LoggingEhcache.class,eviction=org.apache.ibatis.cache.decorators.LruCache.class,flushInterval=100,size=100" /&gt;
           &lt;property name=".*BarMapper"
                      value="implementation=org.mybatis.caches.ehcache.LoggingEhcache.class" /&gt;
           ...
  <p/>
       &lt;/plugin&gt;
       ...
  <p/>
   &lt;/context&gt;
  &lt;/generatorConfiguration&gt;
  </pre></tt>
  This plugin can deal with any number of properties defined using following pattern:<br/>
  <ol>
  <li><strong>name</strong> is a regular expression to match a fully qualified name of the class.</li>
  <li><strong>value</strong> is the value of the @CacheNamespace annotation</li>
  </ol>