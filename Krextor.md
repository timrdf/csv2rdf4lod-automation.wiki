[Krextor](http://kwarc.info/projects/krextor/) is a shining example of using [XSLTDoc](http://www.pnp-software.com/XSLTdoc/index.html) to document XSLT code. I was able to get up and running with XSLTdoc on my own code in about 20 minutes, and now all I want to do is go document my code! But I'll stick to documenting how to use Christoph's Krextor instead.

<http://trac.kwarc.info/krextor/wiki/YourOwnExtraction#GettingStarted>

### My first input

```
<EMSDataSet xsi:schemaLocation="http://www.nemsis.org http://www.nemsis.org/media/XSD/EMSDataSet.xsd" 
            xmlns="http://www.nemsis.org" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
   <Header>

...

         <E05>
            <E05_02 xsi:nil="true"/>
            <E05_03>2008-10-30T00:05:51.0Z</E05_03>
            <E05_04>2008-10-30T00:06:04.0Z</E05_04>
            <E05_05>2008-10-30T00:06:57.0Z</E05_05>
            <E05_06>2008-10-30T00:15:43.0Z</E05_06>
            <E05_07>2008-10-30T00:20:05.0Z</E05_07>
            <E05_09>2008-10-30T00:40:56.0Z</E05_09>
            <E05_10>2008-10-30T00:49:11.0Z</E05_10>
            <E05_11>2008-10-30T01:05:24.0Z</E05_11>
            <E05_13 xsi:nil="true"/>
         </E05>
         <E06>
            <E06_01_0>
               <E06_01>WATSONSKI</E06_01>
               <E06_02>LAURA</E06_02>
               <E06_03>L</E06_03>
            </E06_01_0>
            <E06_04_0>
               <E06_04>3050 ROSA L PARKS AVENUE</E06_04>
               <E06_05>51000</E06_05>
               <E06_07>01</E06_07>
               <E06_08>36105</E06_08>
            </E06_04_0>
            <E06_06>01101</E06_06>
            <E06_10>424509000</E06_10>
            <E06_11>655</E06_11>
            <E06_12>670</E06_12>
            <E06_13>695</E06_13>
            <E06_14_0>
               <E06_14>69</E06_14>
               <E06_15>715</E06_15>
            </E06_14_0>
            <E06_16>1938-12-25</E06_16>
            <E06_17>3342621963</E06_17>
         </E06>

...

      </Record>
   </Header>
</EMSDataSet>

```