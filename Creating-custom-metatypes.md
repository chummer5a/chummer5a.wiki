Creating a custom metatype requires that a custom\_metatypes.xml file be created; to support Priority or Sum to Ten build methods, you will also be required to make an amend\_priorities.xml file.

# custom\_metatypes.xml example

```xml
<chummer>
  <categories>
    <category>Metahuman</category>
    <category>Metavariant</category>
    <category>Metasapient</category>
    <category>Shapeshifter</category>
  </categories>
  <metatypes>
    <!-- Region Metahuman -->
    <metatype>
      <id>d200378b-7db6-4dc3-81a9-aa511c65dac8</id>
      <name>Custom Template</name>
      <karma>0</karma>
      <category>Metasapient</category>
      <bodmin>1</bodmin>
      <bodmax>6</bodmax>
      <bodaug>10</bodaug>
      <agimin>1</agimin>
      <agimax>6</agimax>
      <agiaug>10</agiaug>
      <reamin>1</reamin>
      <reamax>6</reamax>
      <reaaug>10</reaaug>
      <strmin>1</strmin>
      <strmax>6</strmax>
      <straug>10</straug>
      <chamin>1</chamin>
      <chamax>6</chamax>
      <chaaug>10</chaaug>
      <intmin>1</intmin>
      <intmax>6</intmax>
      <intaug>10</intaug>
      <logmin>1</logmin>
      <logmax>6</logmax>
      <logaug>10</logaug>
      <wilmin>1</wilmin>
      <wilmax>6</wilmax>
      <wilaug>10</wilaug>
      <inimin>2</inimin>
      <inimax>12</inimax>
      <iniaug>20</iniaug>
      <edgmin>2</edgmin>
      <edgmax>7</edgmax>
      <edgaug>7</edgaug>
      <magmin>1</magmin>
      <magmax>6</magmax>
      <magaug>6</magaug>
      <resmin>1</resmin>
      <resmax>6</resmax>
      <resaug>6</resaug>
      <essmin>0</essmin>
      <essmax>6</essmax>
      <essaug>6</essaug>
      <depmin>0</depmin>
      <depmax>0</depmax>
      <depaug>0</depaug>
      <walk>2/1/0</walk>
      <run>4/0/0</run>
      <sprint>2/1/0</sprint>
      <bonus />
      <source>SR5</source>
      <page>50</page>
      <metavariants>
        <metavariant>
          <id>1d387739-24a1-4240-bb49-e58008303258</id>
          <name>Custom Metavariant Template</name>
          <category>Metavariant</category>
          <karma>0</karma>
          <bodmin>1</bodmin>
          <bodmax>6</bodmax>
          <bodaug>10</bodaug>
          <agimin>1</agimin>
          <agimax>6</agimax>
          <agiaug>10</agiaug>
          <reamin>1</reamin>
          <reamax>6</reamax>
          <reaaug>10</reaaug>
          <strmin>1</strmin>
          <strmax>6</strmax>
          <straug>10</straug>
          <chamin>1</chamin>
          <chamax>6</chamax>
          <chaaug>10</chaaug>
          <intmin>1</intmin>
          <intmax>6</intmax>
          <intaug>10</intaug>
          <logmin>1</logmin>
          <logmax>6</logmax>
          <logaug>10</logaug>
          <wilmin>1</wilmin>
          <wilmax>6</wilmax>
          <wilaug>10</wilaug>
          <inimin>2</inimin>
          <inimax>12</inimax>
          <iniaug>20</iniaug>
          <edgmin>2</edgmin>
          <edgmax>7</edgmax>
          <edgaug>7</edgaug>
          <magmin>1</magmin>
          <magmax>6</magmax>
          <magaug>6</magaug>
          <resmin>1</resmin>
          <resmax>6</resmax>
          <resaug>6</resaug>
          <essmin>0</essmin>
          <essmax>6</essmax>
          <essaug>6</essaug>
          <depmin>0</depmin>
          <depmax>0</depmax>
          <depaug>0</depaug>
          <bonus />
          <source>SR</source>
          <page>0</page>
        </metavariant>
      </metavariants>
    </metatype>
  </metatypes>
</chummer>
```

\#amend\_priorities.xml example

```xml
<chummer>
  <priorities>
    <priority>
      <name>A - Any metatype</name>
      <value>A,4</value>
      <metatypes>
        <metatype amendoperation="addnode">
          <name>Custom Template</name>
          <value>0</value>
          <karma>10</karma>
          <metavariants>
            <metavariant>
              <name>Custom Metavariant Template</name>
              <value>0</value>
              <karma>10</karma>
            </metavariant>
          </metavariants>
        </metatype>
      </metatypes>
    </priority>
  </priorities>
</chummer>
```
