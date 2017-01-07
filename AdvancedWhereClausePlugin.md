<b>Advanced Clause Example</b>, default mybatis generator sql statement style is: 
<pre>
"select column_list from table where <b>(a and b and c ...) OR (d and e and f ... ) OR (... and ...)</b>",</pre> 

in some case, this is really inconvenient, for example, you want you sql as follow:<br>
<pre>select columns from table where <b>(a or b) and c</b></pre> to suit mybatis generator, you must use its equivalent form 
<pre>
select columns from table where <b>(a and c) or (b and c)</b>,</pre> 
Above example is simple, if clause is complex, it is hard to transform it, there are many duplicated codes to 
write down its equivalent.　AdvancedWhereClausePlugin　can process this very well.
<br>
<b>
&lt;plugin type="net.sourceforge.jweb.mybatis.generator.plugins.AdvancedWhereClausePlugin"/&gt; 
</b>
<br>In you Client java file, You will see
<pre>
YourDomainExample{
...
 protected abstract static class GeneratedCriteria {
   ...
       public Criteria andDomainClumnxxxx(.....) {
            ......
            return (Criteria) this;
        }
        public Criteria <b>orDomainClumnxxxx</b>(.....) {
            ......
            return (Criteria) this;
        }
   ...
 }
}
</pre>
<br>
Code example:
<pre>
YourDomainExample e=new YourDomainExample();
e.createCriteria().orColumnAlogic().orColumnBlogic(); // a or b
... ...
Criteria c1=e.createCriteria();
c1.andColumnClogic(); //c
... ... 
e.and(c1); //(a or b) and c
... ...
mapper.selectByExample(e);
... ...
</pre>