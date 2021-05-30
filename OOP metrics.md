OOP metrics calculated with [jasome](https://github.com/rodhilton/jasome)
Mean values for package metrics calculated with [oop metric caluclator for package metrics](https://github.com/sdumencic/oop-metric-calculator)
[Meaning of each oop metric](https://www.sdmetrics.com/manual/Metrics_package.html)

Mean values for package metrics:
```c
a: 0.03333333333333333
ccrc: 8.888888889
ca: 1.1666666666666667
ce: 1.5
dms: 0.374074074
instability: 0.5925925926666666
noc: 6.0
noi: 0.16666666666666666
```

Mean values for classes:
```c
ahf: 0.5285245066451613
aif: 0.0
aa: 9.972222222222221
ad: 9.972222222222221
ai: 0.0
ait: 0.0
ao: 0.0
av: 5.861111111111111
clrci: 3.986397402117646
cltci: 141.09558823529412
dit: 1.0
hmd: 1.0833333333333333
hmi: 0.0
lcom: 0.7908596340714286
mhf: 0.6843937207575758
mif: 0.0
ma: 7.027777777777778
md: 7.027777777777778
mi: 0.0
mit: 0.0
mo: 0.0
nf: 7.194444444444445
nm: 6.472222222222222
nma: 7.055555555555555
nmi: 0.0
noa: 0.0
noch: 0.0
nod: 0.0
nol: 0.08333333333333333
nopa: 0.0
norm: 0.0
npf: 1.8888888888888888
npm: 5.5
nsf: 1.1111111111111112
nsm: 0.0
pmr: 0.6843937207575758
pmi: 0.0
rtloc: 156.22222222222223
six: 0.0
wmc: 28.36111111111111
```

Mean values for methods:
```c
ci: 18.886811023622048
di: 1.1190944881889764
fin: 0.3346456692913386
fout: 0.3346456692913386
iovars: 1.1299212598425197
mclc: 7.275590551181103
nbd: 1.9921259842519685
ncomp: 6.051181102362205
nop: 0.7204724409448819
nvar: 1.2244094488188977
si: 17.76771653543307
vg: 4.019685039370079
```

```c
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<Project sourceDir="/home/stella/Documents/programsko/jasome-0.6.8-alpha/../forwardToThePast">
    <Metrics>
        <Metric description="Total Lines of Code" name="TLOC" value="4369"/>
    </Metrics>
    <Packages>
        <Package name="breakout">
            <Metrics>
                <Metric description="Abstractness" name="A" value="0.0"/>
                <Metric description="Class Categorical Relational Cohesion" name="CCRC" value="0.0"/>
                <Metric description="Afferent Coupling" name="Ca" value="0"/>
                <Metric description="Efferent Coupling" name="Ce" value="1"/>
                <Metric description="Normalized Distance from Main Sequence" name="DMS" value="0.0"/>
                <Metric description="Instability" name="I" value="1.0"/>
                <Metric description="Number of Classes" name="NOC" value="4"/>
                <Metric description="Number of Interfaces and Abstract Classes" name="NOI" value="0"/>
                <Metric description="Package Relative System Complexity" name="PkgRCi" value="1.380952381"/>
                <Metric description="Package Total System Complexity" name="PkgTCi" value="29.0"/>
                <Metric description="Total Lines of Code" name="TLOC" value="380"/>
            </Metrics>
            <Classes>
                <Class name="Brick" sourceFile="./app/src/main/java/breakout/Brick.java">
                    <Metrics>
                        <Metric description="Attribute Hiding Factor" name="AHF" value="0.0"/>
                        <Metric description="Attribute Inheritance Factor" name="AIF" value="0.0"/>
                        <Metric description="Number of Attributes (All)" name="Aa" value="7"/>
                        <Metric description="Number of Attributes Defined" name="Ad" value="7"/>
                        <Metric description="Number of Attributes Inherited and Not Overridden" name="Ai" value="0"/>
                        <Metric description="Number of Attributes Inherited (Total)" name="Ait" value="0"/>
                        <Metric description="Number of Attributes Overridden" name="Ao" value="0"/>
                        <Metric description="Number of Public Attributes Defined" name="Av" value="0"/>
                        <Metric description="Class Relative System Complexity" name="ClRCi" value="1.444444444"/>
                        <Metric description="Class Total System Complexity" name="ClTCi" value="13.0"/>
                        <Metric description="Depth of Inheritance Tree" name="DIT" value="1"/>
                        <Metric description="Number of Hidden Methods Defined" name="HMd" value="4"/>
                        <Metric description="Number of Hidden Methods Inherited and Not Overridden" name="HMi" value="0"/>
                        <Metric description="Lack of Cohesion Methods (H-S)" name="LCOM*" value="0.857142857"/>
                        <Metric description="Method Hiding Factor" name="MHF" value="0.555555556"/>
                        <Metric description="Method Inheritance Factor" name="MIF" value="0.0"/>
                        <Metric description="Number of Methods (All)" name="Ma" value="9"/>
                        <Metric description="Number of Methods Defined" name="Md" value="9"/>
                        <Metric description="Number of Methods Inherited and Not Overridden" name="Mi" value="0"/>
                        <Metric description="Number of Methods Inherited (Total)" name="Mit" value="0"/>
                        <Metric description="Number of Methods Overridden" name="Mo" value="0"/>
                        <Metric description="Number of Attributes" name="NF" value="4"/>
                        <Metric description="Number of Methods" name="NM" value="8"/>
                        <Metric description="Number of Methods Added to Inheritance" name="NMA" value="9"/>
                        <Metric description="Number of Inherited Methods" name="NMI" value="0"/>
                        <Metric description="Number of Ancestors" name="NOA" value="0"/>
                        <Metric description="Number of Children" name="NOCh" value="0"/>
                        <Metric description="Number of Descendants" name="NOD" value="0"/>
                        <Metric description="Number of Links" name="NOL" value="0"/>
                        <Metric description="Number of Parents" name="NOPa" value="0"/>
                        <Metric description="Number of Overridden Methods" name="NORM" value="0"/>
                        <Metric description="Number of Public Attributes" name="NPF" value="0"/>
                        <Metric description="Number of Public Methods" name="NPM" value="5"/>
                        <Metric description="Number of Static Attributes" name="NSF" value="0"/>
                        <Metric description="Number of Static Methods" name="NSM" value="0"/>
                        <Metric description="Public Methods Ratio" name="PMR" value="0.555555556"/>
                        <Metric description="Number of Public Methods Defined" name="PMd" value="5"/>
                        <Metric description="Number of Public Methods Inherited and Not Overridden" name="PMi" value="0"/>
                        <Metric description="Raw Total Lines of Code" name="RTLOC" value="51"/>
                        <Metric description="Specialization Index" name="SIX" value="0.0"/>
                        <Metric description="Total Lines of Code" name="TLOC" value="40"/>
                        <Metric description="Weighted methods per Class" name="WMC" value="9"/>
                    </Metrics>
                    <Methods>
                        <Method constructor="true" lineEnd="23" lineStart="12" name="Brick Brick(Bitmap color, int row, int column, int width, int height)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="6.0"/>
                                <Metric description="Data Complexity" name="Di" value="6.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="6"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="10"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="10"/>
                                <Metric description="Number of Parameters" name="NOP" value="5"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="10"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="27" lineStart="25" name="RectF getRect()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="35" lineStart="33" name="boolean getVisibility()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="39" lineStart="37" name="public Bitmap getColor()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="51" lineStart="49" name="public int getBottom()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="43" lineStart="41" name="public int getLeft()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="55" lineStart="53" name="public int getRight()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="47" lineStart="45" name="public int getTop()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="31" lineStart="29" name="void setInvisible()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                    </Methods>
                </Class>
                <Class name="GameOver" sourceFile="./app/src/main/java/breakout/GameOver.java">
                    <Metrics>
                        <Metric description="Attribute Hiding Factor" name="AHF" value="1.0"/>
                        <Metric description="Attribute Inheritance Factor" name="AIF" value="0.0"/>
                        <Metric description="Number of Attributes (All)" name="Aa" value="4"/>
                        <Metric description="Number of Attributes Defined" name="Ad" value="4"/>
                        <Metric description="Number of Attributes Inherited and Not Overridden" name="Ai" value="0"/>
                        <Metric description="Number of Attributes Inherited (Total)" name="Ait" value="0"/>
                        <Metric description="Number of Attributes Overridden" name="Ao" value="0"/>
                        <Metric description="Number of Public Attributes Defined" name="Av" value="4"/>
                        <Metric description="Class Relative System Complexity" name="ClRCi" value="1.0"/>
                        <Metric description="Class Total System Complexity" name="ClTCi" value="3.0"/>
                        <Metric description="Depth of Inheritance Tree" name="DIT" value="1"/>
                        <Metric description="Number of Hidden Methods Defined" name="HMd" value="0"/>
                        <Metric description="Number of Hidden Methods Inherited and Not Overridden" name="HMi" value="0"/>
                        <Metric description="Lack of Cohesion Methods (H-S)" name="LCOM*" value="1.0"/>
                        <Metric description="Method Hiding Factor" name="MHF" value="1.0"/>
                        <Metric description="Method Inheritance Factor" name="MIF" value="0.0"/>
                        <Metric description="Number of Methods (All)" name="Ma" value="3"/>
                        <Metric description="Number of Methods Defined" name="Md" value="3"/>
                        <Metric description="Number of Methods Inherited and Not Overridden" name="Mi" value="0"/>
                        <Metric description="Number of Methods Inherited (Total)" name="Mit" value="0"/>
                        <Metric description="Number of Methods Overridden" name="Mo" value="0"/>
                        <Metric description="Number of Attributes" name="NF" value="4"/>
                        <Metric description="Number of Methods" name="NM" value="3"/>
                        <Metric description="Number of Methods Added to Inheritance" name="NMA" value="3"/>
                        <Metric description="Number of Inherited Methods" name="NMI" value="0"/>
                        <Metric description="Number of Ancestors" name="NOA" value="0"/>
                        <Metric description="Number of Children" name="NOCh" value="0"/>
                        <Metric description="Number of Descendants" name="NOD" value="0"/>
                        <Metric description="Number of Links" name="NOL" value="0"/>
                        <Metric description="Number of Parents" name="NOPa" value="0"/>
                        <Metric description="Number of Overridden Methods" name="NORM" value="0"/>
                        <Metric description="Number of Public Attributes" name="NPF" value="0"/>
                        <Metric description="Number of Public Methods" name="NPM" value="3"/>
                        <Metric description="Number of Static Attributes" name="NSF" value="0"/>
                        <Metric description="Number of Static Methods" name="NSM" value="0"/>
                        <Metric description="Public Methods Ratio" name="PMR" value="1.0"/>
                        <Metric description="Number of Public Methods Defined" name="PMd" value="3"/>
                        <Metric description="Number of Public Methods Inherited and Not Overridden" name="PMi" value="0"/>
                        <Metric description="Raw Total Lines of Code" name="RTLOC" value="38"/>
                        <Metric description="Specialization Index" name="SIX" value="0.0"/>
                        <Metric description="Total Lines of Code" name="TLOC" value="33"/>
                        <Metric description="Weighted methods per Class" name="WMC" value="4"/>
                    </Metrics>
                    <Methods>
                        <Method constructor="false" lineEnd="52" lineStart="50" name="public void exit(View view)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="42" lineStart="23" name="public void onCreate(@Nullable Bundle savedInstanceState)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="5"/>
                                <Metric description="Nested Block Depth" name="NBD" value="2"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="3"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="2"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="19"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="2"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="48" lineStart="44" name="public void restart(View view)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="5"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                    </Methods>
                </Class>
                <Class name="GameView" sourceFile="./app/src/main/java/breakout/GameView.java">
                    <Metrics>
                        <Metric description="Attribute Hiding Factor" name="AHF" value="1.0"/>
                        <Metric description="Attribute Inheritance Factor" name="AIF" value="0.0"/>
                        <Metric description="Number of Attributes (All)" name="Aa" value="35"/>
                        <Metric description="Number of Attributes Defined" name="Ad" value="35"/>
                        <Metric description="Number of Attributes Inherited and Not Overridden" name="Ai" value="0"/>
                        <Metric description="Number of Attributes Inherited (Total)" name="Ait" value="0"/>
                        <Metric description="Number of Attributes Overridden" name="Ao" value="0"/>
                        <Metric description="Number of Public Attributes Defined" name="Av" value="35"/>
                        <Metric description="Class Relative System Complexity" name="ClRCi" value="1.5"/>
                        <Metric description="Class Total System Complexity" name="ClTCi" value="6.0"/>
                        <Metric description="Depth of Inheritance Tree" name="DIT" value="1"/>
                        <Metric description="Number of Hidden Methods Defined" name="HMd" value="2"/>
                        <Metric description="Number of Hidden Methods Inherited and Not Overridden" name="HMi" value="0"/>
                        <Metric description="Lack of Cohesion Methods (H-S)" name="LCOM*" value="0.761904762"/>
                        <Metric description="Method Hiding Factor" name="MHF" value="0.5"/>
                        <Metric description="Method Inheritance Factor" name="MIF" value="0.0"/>
                        <Metric description="Number of Methods (All)" name="Ma" value="4"/>
                        <Metric description="Number of Methods Defined" name="Md" value="4"/>
                        <Metric description="Number of Methods Inherited and Not Overridden" name="Mi" value="0"/>
                        <Metric description="Number of Methods Inherited (Total)" name="Mit" value="0"/>
                        <Metric description="Number of Methods Overridden" name="Mo" value="0"/>
                        <Metric description="Number of Attributes" name="NF" value="25"/>
                        <Metric description="Number of Methods" name="NM" value="3"/>
                        <Metric description="Number of Methods Added to Inheritance" name="NMA" value="4"/>
                        <Metric description="Number of Inherited Methods" name="NMI" value="0"/>
                        <Metric description="Number of Ancestors" name="NOA" value="0"/>
                        <Metric description="Number of Children" name="NOCh" value="0"/>
                        <Metric description="Number of Descendants" name="NOD" value="0"/>
                        <Metric description="Number of Links" name="NOL" value="0"/>
                        <Metric description="Number of Parents" name="NOPa" value="0"/>
                        <Metric description="Number of Overridden Methods" name="NORM" value="0"/>
                        <Metric description="Number of Public Attributes" name="NPF" value="0"/>
                        <Metric description="Number of Public Methods" name="NPM" value="1"/>
                        <Metric description="Number of Static Attributes" name="NSF" value="0"/>
                        <Metric description="Number of Static Methods" name="NSM" value="0"/>
                        <Metric description="Public Methods Ratio" name="PMR" value="0.5"/>
                        <Metric description="Number of Public Methods Defined" name="PMd" value="2"/>
                        <Metric description="Number of Public Methods Inherited and Not Overridden" name="PMi" value="0"/>
                        <Metric description="Raw Total Lines of Code" name="RTLOC" value="339"/>
                        <Metric description="Specialization Index" name="SIX" value="0.0"/>
                        <Metric description="Total Lines of Code" name="TLOC" value="288"/>
                        <Metric description="Weighted methods per Class" name="WMC" value="71"/>
                    </Metrics>
                    <Methods>
                        <Method constructor="false" lineEnd="362" lineStart="358" name="private int xVelocity()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="5"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="330" lineStart="112" name="protected void onDraw(Canvas canvas)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="140"/>
                                <Metric description="Nested Block Depth" name="NBD" value="10"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="113"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="27"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="186"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="61"/>
                            </Metrics>
                        </Method>
                        <Method constructor="true" lineEnd="110" lineStart="57" name="public GameView GameView(Context context)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="2.0"/>
                                <Metric description="Data Complexity" name="Di" value="2.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="2"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="23"/>
                                <Metric description="Nested Block Depth" name="NBD" value="3"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="21"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="2"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="45"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="3"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="356" lineStart="332" name="public boolean onTouchEvent(MotionEvent event)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="2.0"/>
                                <Metric description="Data Complexity" name="Di" value="2.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="2"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="16"/>
                                <Metric description="Nested Block Depth" name="NBD" value="5"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="9"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="7"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="25"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="6"/>
                            </Metrics>
                        </Method>
                    </Methods>
                </Class>
                <Class name="Velocity" sourceFile="./app/src/main/java/breakout/Velocity.java">
                    <Metrics>
                        <Metric description="Attribute Hiding Factor" name="AHF" value="0.0"/>
                        <Metric description="Attribute Inheritance Factor" name="AIF" value="0.0"/>
                        <Metric description="Number of Attributes (All)" name="Aa" value="2"/>
                        <Metric description="Number of Attributes Defined" name="Ad" value="2"/>
                        <Metric description="Number of Attributes Inherited and Not Overridden" name="Ai" value="0"/>
                        <Metric description="Number of Attributes Inherited (Total)" name="Ait" value="0"/>
                        <Metric description="Number of Attributes Overridden" name="Ao" value="0"/>
                        <Metric description="Number of Public Attributes Defined" name="Av" value="0"/>
                        <Metric description="Class Relative System Complexity" name="ClRCi" value="1.4"/>
                        <Metric description="Class Total System Complexity" name="ClTCi" value="7.0"/>
                        <Metric description="Depth of Inheritance Tree" name="DIT" value="1"/>
                        <Metric description="Number of Hidden Methods Defined" name="HMd" value="0"/>
                        <Metric description="Number of Hidden Methods Inherited and Not Overridden" name="HMi" value="0"/>
                        <Metric description="Lack of Cohesion Methods (H-S)" name="LCOM*" value="0.5"/>
                        <Metric description="Method Hiding Factor" name="MHF" value="1.0"/>
                        <Metric description="Method Inheritance Factor" name="MIF" value="0.0"/>
                        <Metric description="Number of Methods (All)" name="Ma" value="5"/>
                        <Metric description="Number of Methods Defined" name="Md" value="5"/>
                        <Metric description="Number of Methods Inherited and Not Overridden" name="Mi" value="0"/>
                        <Metric description="Number of Methods Inherited (Total)" name="Mit" value="0"/>
                        <Metric description="Number of Methods Overridden" name="Mo" value="0"/>
                        <Metric description="Number of Attributes" name="NF" value="1"/>
                        <Metric description="Number of Methods" name="NM" value="4"/>
                        <Metric description="Number of Methods Added to Inheritance" name="NMA" value="5"/>
                        <Metric description="Number of Inherited Methods" name="NMI" value="0"/>
                        <Metric description="Number of Ancestors" name="NOA" value="0"/>
                        <Metric description="Number of Children" name="NOCh" value="0"/>
                        <Metric description="Number of Descendants" name="NOD" value="0"/>
                        <Metric description="Number of Links" name="NOL" value="0"/>
                        <Metric description="Number of Parents" name="NOPa" value="0"/>
                        <Metric description="Number of Overridden Methods" name="NORM" value="0"/>
                        <Metric description="Number of Public Attributes" name="NPF" value="0"/>
                        <Metric description="Number of Public Methods" name="NPM" value="4"/>
                        <Metric description="Number of Static Attributes" name="NSF" value="0"/>
                        <Metric description="Number of Static Methods" name="NSM" value="0"/>
                        <Metric description="Public Methods Ratio" name="PMR" value="1.0"/>
                        <Metric description="Number of Public Methods Defined" name="PMd" value="5"/>
                        <Metric description="Number of Public Methods Inherited and Not Overridden" name="PMi" value="0"/>
                        <Metric description="Raw Total Lines of Code" name="RTLOC" value="24"/>
                        <Metric description="Specialization Index" name="SIX" value="0.0"/>
                        <Metric description="Total Lines of Code" name="TLOC" value="19"/>
                        <Metric description="Weighted methods per Class" name="WMC" value="5"/>
                    </Metrics>
                    <Methods>
                        <Method constructor="true" lineEnd="9" lineStart="6" name="public Velocity Velocity(int x, int y)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="3.0"/>
                                <Metric description="Data Complexity" name="Di" value="3.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="3"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="2"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="4"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="13" lineStart="11" name="public int getX()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="21" lineStart="19" name="public int getY()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="17" lineStart="15" name="public void setX(int x)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="25" lineStart="23" name="public void setY(int y)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                    </Methods>
                </Class>
            </Classes>
        </Package>
        <Package name="com.example.myapplication">
            <Metrics>
                <Metric description="Abstractness" name="A" value="0.0"/>
                <Metric description="Class Categorical Relational Cohesion" name="CCRC" value="0.0"/>
                <Metric description="Afferent Coupling" name="Ca" value="4"/>
                <Metric description="Efferent Coupling" name="Ce" value="5"/>
                <Metric description="Normalized Distance from Main Sequence" name="DMS" value="0.444444444"/>
                <Metric description="Instability" name="I" value="0.555555556"/>
                <Metric description="Number of Classes" name="NOC" value="9"/>
                <Metric description="Number of Interfaces and Abstract Classes" name="NOI" value="0"/>
                <Metric description="Package Relative System Complexity" name="PkgRCi" value="0.5"/>
                <Metric description="Package Total System Complexity" name="PkgTCi" value="15.0"/>
                <Metric description="Total Lines of Code" name="TLOC" value="242"/>
            </Metrics>
            <Classes>
                <Class name="BreakoutActivity" sourceFile="./app/src/main/java/com/example/myapplication/BreakoutActivity.java">
                    <Metrics>
                        <Metric description="Attribute Hiding Factor" name="AHF" value="1.0"/>
                        <Metric description="Attribute Inheritance Factor" name="AIF" value="0.0"/>
                        <Metric description="Number of Attributes (All)" name="Aa" value="4"/>
                        <Metric description="Number of Attributes Defined" name="Ad" value="4"/>
                        <Metric description="Number of Attributes Inherited and Not Overridden" name="Ai" value="0"/>
                        <Metric description="Number of Attributes Inherited (Total)" name="Ait" value="0"/>
                        <Metric description="Number of Attributes Overridden" name="Ao" value="0"/>
                        <Metric description="Number of Public Attributes Defined" name="Av" value="4"/>
                        <Metric description="Class Relative System Complexity" name="ClRCi" value="0.75"/>
                        <Metric description="Class Total System Complexity" name="ClTCi" value="3.0"/>
                        <Metric description="Depth of Inheritance Tree" name="DIT" value="1"/>
                        <Metric description="Number of Hidden Methods Defined" name="HMd" value="2"/>
                        <Metric description="Number of Hidden Methods Inherited and Not Overridden" name="HMi" value="0"/>
                        <Metric description="Lack of Cohesion Methods (H-S)" name="LCOM*" value="0.75"/>
                        <Metric description="Method Hiding Factor" name="MHF" value="0.5"/>
                        <Metric description="Method Inheritance Factor" name="MIF" value="0.0"/>
                        <Metric description="Number of Methods (All)" name="Ma" value="4"/>
                        <Metric description="Number of Methods Defined" name="Md" value="4"/>
                        <Metric description="Number of Methods Inherited and Not Overridden" name="Mi" value="0"/>
                        <Metric description="Number of Methods Inherited (Total)" name="Mit" value="0"/>
                        <Metric description="Number of Methods Overridden" name="Mo" value="0"/>
                        <Metric description="Number of Attributes" name="NF" value="4"/>
                        <Metric description="Number of Methods" name="NM" value="4"/>
                        <Metric description="Number of Methods Added to Inheritance" name="NMA" value="4"/>
                        <Metric description="Number of Inherited Methods" name="NMI" value="0"/>
                        <Metric description="Number of Ancestors" name="NOA" value="0"/>
                        <Metric description="Number of Children" name="NOCh" value="0"/>
                        <Metric description="Number of Descendants" name="NOD" value="0"/>
                        <Metric description="Number of Links" name="NOL" value="0"/>
                        <Metric description="Number of Parents" name="NOPa" value="0"/>
                        <Metric description="Number of Overridden Methods" name="NORM" value="0"/>
                        <Metric description="Number of Public Attributes" name="NPF" value="1"/>
                        <Metric description="Number of Public Methods" name="NPM" value="2"/>
                        <Metric description="Number of Static Attributes" name="NSF" value="1"/>
                        <Metric description="Number of Static Methods" name="NSM" value="0"/>
                        <Metric description="Public Methods Ratio" name="PMR" value="0.5"/>
                        <Metric description="Number of Public Methods Defined" name="PMd" value="2"/>
                        <Metric description="Number of Public Methods Inherited and Not Overridden" name="PMi" value="0"/>
                        <Metric description="Raw Total Lines of Code" name="RTLOC" value="53"/>
                        <Metric description="Specialization Index" name="SIX" value="0.0"/>
                        <Metric description="Total Lines of Code" name="TLOC" value="41"/>
                        <Metric description="Weighted methods per Class" name="WMC" value="6"/>
                    </Metrics>
                    <Methods>
                        <Method constructor="false" lineEnd="48" lineStart="46" name="private void closeGame()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="44" lineStart="22" name="protected void onCreate(Bundle savedInstanceState)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="1"/>
                                <Metric description="Nested Block Depth" name="NBD" value="2"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="1"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="15"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="2"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="67" lineStart="55" name="public void audioPref(View view)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="1"/>
                                <Metric description="Nested Block Depth" name="NBD" value="2"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="1"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="13"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="2"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="53" lineStart="50" name="public void startGame(View view)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="4"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                    </Methods>
                </Class>
                <Class name="ExampleInstrumentedTest" sourceFile="./app/src/androidTest/java/com/example/myapplication/ExampleInstrumentedTest.java">
                    <Metrics>
                        <Metric description="Number of Attributes (All)" name="Aa" value="0"/>
                        <Metric description="Number of Attributes Defined" name="Ad" value="0"/>
                        <Metric description="Number of Attributes Inherited and Not Overridden" name="Ai" value="0"/>
                        <Metric description="Number of Attributes Inherited (Total)" name="Ait" value="0"/>
                        <Metric description="Number of Attributes Overridden" name="Ao" value="0"/>
                        <Metric description="Number of Public Attributes Defined" name="Av" value="0"/>
                        <Metric description="Class Relative System Complexity" name="ClRCi" value="0.0"/>
                        <Metric description="Class Total System Complexity" name="ClTCi" value="0.0"/>
                        <Metric description="Depth of Inheritance Tree" name="DIT" value="1"/>
                        <Metric description="Number of Hidden Methods Defined" name="HMd" value="0"/>
                        <Metric description="Number of Hidden Methods Inherited and Not Overridden" name="HMi" value="0"/>
                        <Metric description="Method Hiding Factor" name="MHF" value="1.0"/>
                        <Metric description="Method Inheritance Factor" name="MIF" value="0.0"/>
                        <Metric description="Number of Methods (All)" name="Ma" value="1"/>
                        <Metric description="Number of Methods Defined" name="Md" value="1"/>
                        <Metric description="Number of Methods Inherited and Not Overridden" name="Mi" value="0"/>
                        <Metric description="Number of Methods Inherited (Total)" name="Mit" value="0"/>
                        <Metric description="Number of Methods Overridden" name="Mo" value="0"/>
                        <Metric description="Number of Attributes" name="NF" value="0"/>
                        <Metric description="Number of Methods" name="NM" value="1"/>
                        <Metric description="Number of Methods Added to Inheritance" name="NMA" value="1"/>
                        <Metric description="Number of Inherited Methods" name="NMI" value="0"/>
                        <Metric description="Number of Ancestors" name="NOA" value="0"/>
                        <Metric description="Number of Children" name="NOCh" value="0"/>
                        <Metric description="Number of Descendants" name="NOD" value="0"/>
                        <Metric description="Number of Links" name="NOL" value="0"/>
                        <Metric description="Number of Parents" name="NOPa" value="0"/>
                        <Metric description="Number of Overridden Methods" name="NORM" value="0"/>
                        <Metric description="Number of Public Attributes" name="NPF" value="0"/>
                        <Metric description="Number of Public Methods" name="NPM" value="1"/>
                        <Metric description="Number of Static Attributes" name="NSF" value="0"/>
                        <Metric description="Number of Static Methods" name="NSM" value="0"/>
                        <Metric description="Public Methods Ratio" name="PMR" value="1.0"/>
                        <Metric description="Number of Public Methods Defined" name="PMd" value="1"/>
                        <Metric description="Number of Public Methods Inherited and Not Overridden" name="PMi" value="0"/>
                        <Metric description="Raw Total Lines of Code" name="RTLOC" value="9"/>
                        <Metric description="Specialization Index" name="SIX" value="0.0"/>
                        <Metric description="Total Lines of Code" name="TLOC" value="6"/>
                        <Metric description="Weighted methods per Class" name="WMC" value="1"/>
                    </Metrics>
                    <Methods>
                        <Method constructor="false" lineEnd="25" lineStart="20" name="public void useAppContext()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="4"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                    </Methods>
                </Class>
                <Class name="ExampleUnitTest" sourceFile="./app/src/test/java/com/example/myapplication/ExampleUnitTest.java">
                    <Metrics>
                        <Metric description="Number of Attributes (All)" name="Aa" value="0"/>
                        <Metric description="Number of Attributes Defined" name="Ad" value="0"/>
                        <Metric description="Number of Attributes Inherited and Not Overridden" name="Ai" value="0"/>
                        <Metric description="Number of Attributes Inherited (Total)" name="Ait" value="0"/>
                        <Metric description="Number of Attributes Overridden" name="Ao" value="0"/>
                        <Metric description="Number of Public Attributes Defined" name="Av" value="0"/>
                        <Metric description="Class Relative System Complexity" name="ClRCi" value="0.0"/>
                        <Metric description="Class Total System Complexity" name="ClTCi" value="0.0"/>
                        <Metric description="Depth of Inheritance Tree" name="DIT" value="1"/>
                        <Metric description="Number of Hidden Methods Defined" name="HMd" value="0"/>
                        <Metric description="Number of Hidden Methods Inherited and Not Overridden" name="HMi" value="0"/>
                        <Metric description="Method Hiding Factor" name="MHF" value="1.0"/>
                        <Metric description="Method Inheritance Factor" name="MIF" value="0.0"/>
                        <Metric description="Number of Methods (All)" name="Ma" value="1"/>
                        <Metric description="Number of Methods Defined" name="Md" value="1"/>
                        <Metric description="Number of Methods Inherited and Not Overridden" name="Mi" value="0"/>
                        <Metric description="Number of Methods Inherited (Total)" name="Mit" value="0"/>
                        <Metric description="Number of Methods Overridden" name="Mo" value="0"/>
                        <Metric description="Number of Attributes" name="NF" value="0"/>
                        <Metric description="Number of Methods" name="NM" value="1"/>
                        <Metric description="Number of Methods Added to Inheritance" name="NMA" value="1"/>
                        <Metric description="Number of Inherited Methods" name="NMI" value="0"/>
                        <Metric description="Number of Ancestors" name="NOA" value="0"/>
                        <Metric description="Number of Children" name="NOCh" value="0"/>
                        <Metric description="Number of Descendants" name="NOD" value="0"/>
                        <Metric description="Number of Links" name="NOL" value="0"/>
                        <Metric description="Number of Parents" name="NOPa" value="0"/>
                        <Metric description="Number of Overridden Methods" name="NORM" value="0"/>
                        <Metric description="Number of Public Attributes" name="NPF" value="0"/>
                        <Metric description="Number of Public Methods" name="NPM" value="1"/>
                        <Metric description="Number of Static Attributes" name="NSF" value="0"/>
                        <Metric description="Number of Static Methods" name="NSM" value="0"/>
                        <Metric description="Public Methods Ratio" name="PMR" value="1.0"/>
                        <Metric description="Number of Public Methods Defined" name="PMd" value="1"/>
                        <Metric description="Number of Public Methods Inherited and Not Overridden" name="PMi" value="0"/>
                        <Metric description="Raw Total Lines of Code" name="RTLOC" value="6"/>
                        <Metric description="Specialization Index" name="SIX" value="0.0"/>
                        <Metric description="Total Lines of Code" name="TLOC" value="5"/>
                        <Metric description="Weighted methods per Class" name="WMC" value="1"/>
                    </Metrics>
                    <Methods>
                        <Method constructor="false" lineEnd="16" lineStart="13" name="public void addition_isCorrect()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="1"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="1"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                    </Methods>
                </Class>
                <Class name="MainActivity" sourceFile="./app/src/main/java/com/example/myapplication/MainActivity.java">
                    <Metrics>
                        <Metric description="Attribute Hiding Factor" name="AHF" value="0.0"/>
                        <Metric description="Attribute Inheritance Factor" name="AIF" value="0.0"/>
                        <Metric description="Number of Attributes (All)" name="Aa" value="1"/>
                        <Metric description="Number of Attributes Defined" name="Ad" value="1"/>
                        <Metric description="Number of Attributes Inherited and Not Overridden" name="Ai" value="0"/>
                        <Metric description="Number of Attributes Inherited (Total)" name="Ait" value="0"/>
                        <Metric description="Number of Attributes Overridden" name="Ao" value="0"/>
                        <Metric description="Number of Public Attributes Defined" name="Av" value="0"/>
                        <Metric description="Class Relative System Complexity" name="ClRCi" value="0.5"/>
                        <Metric description="Class Total System Complexity" name="ClTCi" value="1.0"/>
                        <Metric description="Depth of Inheritance Tree" name="DIT" value="1"/>
                        <Metric description="Number of Hidden Methods Defined" name="HMd" value="1"/>
                        <Metric description="Number of Hidden Methods Inherited and Not Overridden" name="HMi" value="0"/>
                        <Metric description="Lack of Cohesion Methods (H-S)" name="LCOM*" value="1.0"/>
                        <Metric description="Method Hiding Factor" name="MHF" value="0.5"/>
                        <Metric description="Method Inheritance Factor" name="MIF" value="0.0"/>
                        <Metric description="Number of Methods (All)" name="Ma" value="2"/>
                        <Metric description="Number of Methods Defined" name="Md" value="2"/>
                        <Metric description="Number of Methods Inherited and Not Overridden" name="Mi" value="0"/>
                        <Metric description="Number of Methods Inherited (Total)" name="Mit" value="0"/>
                        <Metric description="Number of Methods Overridden" name="Mo" value="0"/>
                        <Metric description="Number of Attributes" name="NF" value="1"/>
                        <Metric description="Number of Methods" name="NM" value="2"/>
                        <Metric description="Number of Methods Added to Inheritance" name="NMA" value="2"/>
                        <Metric description="Number of Inherited Methods" name="NMI" value="0"/>
                        <Metric description="Number of Ancestors" name="NOA" value="0"/>
                        <Metric description="Number of Children" name="NOCh" value="0"/>
                        <Metric description="Number of Descendants" name="NOD" value="0"/>
                        <Metric description="Number of Links" name="NOL" value="0"/>
                        <Metric description="Number of Parents" name="NOPa" value="0"/>
                        <Metric description="Number of Overridden Methods" name="NORM" value="0"/>
                        <Metric description="Number of Public Attributes" name="NPF" value="0"/>
                        <Metric description="Number of Public Methods" name="NPM" value="1"/>
                        <Metric description="Number of Static Attributes" name="NSF" value="0"/>
                        <Metric description="Number of Static Methods" name="NSM" value="0"/>
                        <Metric description="Public Methods Ratio" name="PMR" value="0.5"/>
                        <Metric description="Number of Public Methods Defined" name="PMd" value="1"/>
                        <Metric description="Number of Public Methods Inherited and Not Overridden" name="PMi" value="0"/>
                        <Metric description="Raw Total Lines of Code" name="RTLOC" value="28"/>
                        <Metric description="Specialization Index" name="SIX" value="0.0"/>
                        <Metric description="Total Lines of Code" name="TLOC" value="13"/>
                        <Metric description="Weighted methods per Class" name="WMC" value="2"/>
                    </Metrics>
                    <Methods>
                        <Method constructor="false" lineEnd="31" lineStart="19" name="protected void onCreate(Bundle savedInstanceState)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="2"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="6"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="36" lineStart="33" name="public void openActivityMenu()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="4"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                    </Methods>
                </Class>
                <Class name="MainMenu" sourceFile="./app/src/main/java/com/example/myapplication/MainMenu.java">
                    <Metrics>
                        <Metric description="Attribute Hiding Factor" name="AHF" value="0.0"/>
                        <Metric description="Attribute Inheritance Factor" name="AIF" value="0.0"/>
                        <Metric description="Number of Attributes (All)" name="Aa" value="6"/>
                        <Metric description="Number of Attributes Defined" name="Ad" value="6"/>
                        <Metric description="Number of Attributes Inherited and Not Overridden" name="Ai" value="0"/>
                        <Metric description="Number of Attributes Inherited (Total)" name="Ait" value="0"/>
                        <Metric description="Number of Attributes Overridden" name="Ao" value="0"/>
                        <Metric description="Number of Public Attributes Defined" name="Av" value="0"/>
                        <Metric description="Class Relative System Complexity" name="ClRCi" value="0.142857143"/>
                        <Metric description="Class Total System Complexity" name="ClTCi" value="1.0"/>
                        <Metric description="Depth of Inheritance Tree" name="DIT" value="1"/>
                        <Metric description="Number of Hidden Methods Defined" name="HMd" value="1"/>
                        <Metric description="Number of Hidden Methods Inherited and Not Overridden" name="HMi" value="0"/>
                        <Metric description="Lack of Cohesion Methods (H-S)" name="LCOM*" value="1.0"/>
                        <Metric description="Method Hiding Factor" name="MHF" value="0.857142857"/>
                        <Metric description="Method Inheritance Factor" name="MIF" value="0.0"/>
                        <Metric description="Number of Methods (All)" name="Ma" value="7"/>
                        <Metric description="Number of Methods Defined" name="Md" value="7"/>
                        <Metric description="Number of Methods Inherited and Not Overridden" name="Mi" value="0"/>
                        <Metric description="Number of Methods Inherited (Total)" name="Mit" value="0"/>
                        <Metric description="Number of Methods Overridden" name="Mo" value="0"/>
                        <Metric description="Number of Attributes" name="NF" value="1"/>
                        <Metric description="Number of Methods" name="NM" value="7"/>
                        <Metric description="Number of Methods Added to Inheritance" name="NMA" value="7"/>
                        <Metric description="Number of Inherited Methods" name="NMI" value="0"/>
                        <Metric description="Number of Ancestors" name="NOA" value="0"/>
                        <Metric description="Number of Children" name="NOCh" value="0"/>
                        <Metric description="Number of Descendants" name="NOD" value="0"/>
                        <Metric description="Number of Links" name="NOL" value="0"/>
                        <Metric description="Number of Parents" name="NOPa" value="0"/>
                        <Metric description="Number of Overridden Methods" name="NORM" value="0"/>
                        <Metric description="Number of Public Attributes" name="NPF" value="0"/>
                        <Metric description="Number of Public Methods" name="NPM" value="6"/>
                        <Metric description="Number of Static Attributes" name="NSF" value="0"/>
                        <Metric description="Number of Static Methods" name="NSM" value="0"/>
                        <Metric description="Public Methods Ratio" name="PMR" value="0.857142857"/>
                        <Metric description="Number of Public Methods Defined" name="PMd" value="6"/>
                        <Metric description="Number of Public Methods Inherited and Not Overridden" name="PMi" value="0"/>
                        <Metric description="Raw Total Lines of Code" name="RTLOC" value="92"/>
                        <Metric description="Specialization Index" name="SIX" value="0.0"/>
                        <Metric description="Total Lines of Code" name="TLOC" value="42"/>
                        <Metric description="Weighted methods per Class" name="WMC" value="7"/>
                    </Metrics>
                    <Methods>
                        <Method constructor="false" lineEnd="71" lineStart="19" name="protected void onCreate(Bundle savedInstanceState)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="2"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="16"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="100" lineStart="98" name="public void exit()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="91" lineStart="88" name="public void openBreakout()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="4"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="96" lineStart="93" name="public void openPong()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="4"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="76" lineStart="73" name="public void openSnake()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="4"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="86" lineStart="83" name="public void openSpaceInvaders()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="4"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="81" lineStart="78" name="public void openTetris()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="4"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                    </Methods>
                </Class>
                <Class name="PongActivity" sourceFile="./app/src/main/java/com/example/myapplication/PongActivity.java">
                    <Metrics>
                        <Metric description="Number of Attributes (All)" name="Aa" value="0"/>
                        <Metric description="Number of Attributes Defined" name="Ad" value="0"/>
                        <Metric description="Number of Attributes Inherited and Not Overridden" name="Ai" value="0"/>
                        <Metric description="Number of Attributes Inherited (Total)" name="Ait" value="0"/>
                        <Metric description="Number of Attributes Overridden" name="Ao" value="0"/>
                        <Metric description="Number of Public Attributes Defined" name="Av" value="0"/>
                        <Metric description="Class Relative System Complexity" name="ClRCi" value="1.0"/>
                        <Metric description="Class Total System Complexity" name="ClTCi" value="1.0"/>
                        <Metric description="Depth of Inheritance Tree" name="DIT" value="1"/>
                        <Metric description="Number of Hidden Methods Defined" name="HMd" value="1"/>
                        <Metric description="Number of Hidden Methods Inherited and Not Overridden" name="HMi" value="0"/>
                        <Metric description="Method Hiding Factor" name="MHF" value="0.0"/>
                        <Metric description="Method Inheritance Factor" name="MIF" value="0.0"/>
                        <Metric description="Number of Methods (All)" name="Ma" value="1"/>
                        <Metric description="Number of Methods Defined" name="Md" value="1"/>
                        <Metric description="Number of Methods Inherited and Not Overridden" name="Mi" value="0"/>
                        <Metric description="Number of Methods Inherited (Total)" name="Mit" value="0"/>
                        <Metric description="Number of Methods Overridden" name="Mo" value="0"/>
                        <Metric description="Number of Attributes" name="NF" value="0"/>
                        <Metric description="Number of Methods" name="NM" value="1"/>
                        <Metric description="Number of Methods Added to Inheritance" name="NMA" value="1"/>
                        <Metric description="Number of Inherited Methods" name="NMI" value="0"/>
                        <Metric description="Number of Ancestors" name="NOA" value="0"/>
                        <Metric description="Number of Children" name="NOCh" value="0"/>
                        <Metric description="Number of Descendants" name="NOD" value="0"/>
                        <Metric description="Number of Links" name="NOL" value="0"/>
                        <Metric description="Number of Parents" name="NOPa" value="0"/>
                        <Metric description="Number of Overridden Methods" name="NORM" value="0"/>
                        <Metric description="Number of Public Attributes" name="NPF" value="0"/>
                        <Metric description="Number of Public Methods" name="NPM" value="0"/>
                        <Metric description="Number of Static Attributes" name="NSF" value="0"/>
                        <Metric description="Number of Static Methods" name="NSM" value="0"/>
                        <Metric description="Public Methods Ratio" name="PMR" value="0.0"/>
                        <Metric description="Number of Public Methods Defined" name="PMd" value="0"/>
                        <Metric description="Number of Public Methods Inherited and Not Overridden" name="PMi" value="0"/>
                        <Metric description="Raw Total Lines of Code" name="RTLOC" value="17"/>
                        <Metric description="Specialization Index" name="SIX" value="0.0"/>
                        <Metric description="Total Lines of Code" name="TLOC" value="8"/>
                        <Metric description="Weighted methods per Class" name="WMC" value="1"/>
                    </Metrics>
                    <Methods>
                        <Method constructor="false" lineEnd="27" lineStart="13" name="protected void onCreate(Bundle savedInstanceState)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="2"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="6"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                    </Methods>
                </Class>
                <Class name="SnakeMain" sourceFile="./app/src/main/java/com/example/myapplication/SnakeMain.java">
                    <Metrics>
                        <Metric description="Attribute Hiding Factor" name="AHF" value="0.875"/>
                        <Metric description="Attribute Inheritance Factor" name="AIF" value="0.0"/>
                        <Metric description="Number of Attributes (All)" name="Aa" value="8"/>
                        <Metric description="Number of Attributes Defined" name="Ad" value="8"/>
                        <Metric description="Number of Attributes Inherited and Not Overridden" name="Ai" value="0"/>
                        <Metric description="Number of Attributes Inherited (Total)" name="Ait" value="0"/>
                        <Metric description="Number of Attributes Overridden" name="Ao" value="0"/>
                        <Metric description="Number of Public Attributes Defined" name="Av" value="7"/>
                        <Metric description="Class Relative System Complexity" name="ClRCi" value="0.333333333"/>
                        <Metric description="Class Total System Complexity" name="ClTCi" value="1.0"/>
                        <Metric description="Depth of Inheritance Tree" name="DIT" value="1"/>
                        <Metric description="Number of Hidden Methods Defined" name="HMd" value="2"/>
                        <Metric description="Number of Hidden Methods Inherited and Not Overridden" name="HMi" value="0"/>
                        <Metric description="Lack of Cohesion Methods (H-S)" name="LCOM*" value="0.8125"/>
                        <Metric description="Method Hiding Factor" name="MHF" value="0.333333333"/>
                        <Metric description="Method Inheritance Factor" name="MIF" value="0.0"/>
                        <Metric description="Number of Methods (All)" name="Ma" value="3"/>
                        <Metric description="Number of Methods Defined" name="Md" value="3"/>
                        <Metric description="Number of Methods Inherited and Not Overridden" name="Mi" value="0"/>
                        <Metric description="Number of Methods Inherited (Total)" name="Mit" value="0"/>
                        <Metric description="Number of Methods Overridden" name="Mo" value="0"/>
                        <Metric description="Number of Attributes" name="NF" value="5"/>
                        <Metric description="Number of Methods" name="NM" value="3"/>
                        <Metric description="Number of Methods Added to Inheritance" name="NMA" value="3"/>
                        <Metric description="Number of Inherited Methods" name="NMI" value="0"/>
                        <Metric description="Number of Ancestors" name="NOA" value="0"/>
                        <Metric description="Number of Children" name="NOCh" value="0"/>
                        <Metric description="Number of Descendants" name="NOD" value="0"/>
                        <Metric description="Number of Links" name="NOL" value="0"/>
                        <Metric description="Number of Parents" name="NOPa" value="0"/>
                        <Metric description="Number of Overridden Methods" name="NORM" value="0"/>
                        <Metric description="Number of Public Attributes" name="NPF" value="4"/>
                        <Metric description="Number of Public Methods" name="NPM" value="1"/>
                        <Metric description="Number of Static Attributes" name="NSF" value="4"/>
                        <Metric description="Number of Static Methods" name="NSM" value="0"/>
                        <Metric description="Public Methods Ratio" name="PMR" value="0.333333333"/>
                        <Metric description="Number of Public Methods Defined" name="PMd" value="1"/>
                        <Metric description="Number of Public Methods Inherited and Not Overridden" name="PMi" value="0"/>
                        <Metric description="Raw Total Lines of Code" name="RTLOC" value="82"/>
                        <Metric description="Specialization Index" name="SIX" value="0.0"/>
                        <Metric description="Total Lines of Code" name="TLOC" value="44"/>
                        <Metric description="Weighted methods per Class" name="WMC" value="4"/>
                    </Metrics>
                    <Methods>
                        <Method constructor="false" lineEnd="95" lineStart="62" name="private void dialogScore()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="4"/>
                                <Metric description="Nested Block Depth" name="NBD" value="2"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="3"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="1"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="19"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="2"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="55" lineStart="33" name="protected void onCreate(Bundle savedInstanceState)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="2"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="15"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="99" lineStart="97" name="public void closeGame()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                    </Methods>
                </Class>
                <Class name="SpaceInvadersActivity" sourceFile="./app/src/main/java/com/example/myapplication/SpaceInvadersActivity.java">
                    <Metrics>
                        <Metric description="Attribute Hiding Factor" name="AHF" value="0.333333333"/>
                        <Metric description="Attribute Inheritance Factor" name="AIF" value="0.0"/>
                        <Metric description="Number of Attributes (All)" name="Aa" value="3"/>
                        <Metric description="Number of Attributes Defined" name="Ad" value="3"/>
                        <Metric description="Number of Attributes Inherited and Not Overridden" name="Ai" value="0"/>
                        <Metric description="Number of Attributes Inherited (Total)" name="Ait" value="0"/>
                        <Metric description="Number of Attributes Overridden" name="Ao" value="0"/>
                        <Metric description="Number of Public Attributes Defined" name="Av" value="1"/>
                        <Metric description="Class Relative System Complexity" name="ClRCi" value="0.666666667"/>
                        <Metric description="Class Total System Complexity" name="ClTCi" value="4.0"/>
                        <Metric description="Depth of Inheritance Tree" name="DIT" value="1"/>
                        <Metric description="Number of Hidden Methods Defined" name="HMd" value="3"/>
                        <Metric description="Number of Hidden Methods Inherited and Not Overridden" name="HMi" value="0"/>
                        <Metric description="Lack of Cohesion Methods (H-S)" name="LCOM*" value="0.8"/>
                        <Metric description="Method Hiding Factor" name="MHF" value="0.5"/>
                        <Metric description="Method Inheritance Factor" name="MIF" value="0.0"/>
                        <Metric description="Number of Methods (All)" name="Ma" value="6"/>
                        <Metric description="Number of Methods Defined" name="Md" value="6"/>
                        <Metric description="Number of Methods Inherited and Not Overridden" name="Mi" value="0"/>
                        <Metric description="Number of Methods Inherited (Total)" name="Mit" value="0"/>
                        <Metric description="Number of Methods Overridden" name="Mo" value="0"/>
                        <Metric description="Number of Attributes" name="NF" value="3"/>
                        <Metric description="Number of Methods" name="NM" value="6"/>
                        <Metric description="Number of Methods Added to Inheritance" name="NMA" value="6"/>
                        <Metric description="Number of Inherited Methods" name="NMI" value="0"/>
                        <Metric description="Number of Ancestors" name="NOA" value="0"/>
                        <Metric description="Number of Children" name="NOCh" value="0"/>
                        <Metric description="Number of Descendants" name="NOD" value="0"/>
                        <Metric description="Number of Links" name="NOL" value="0"/>
                        <Metric description="Number of Parents" name="NOPa" value="0"/>
                        <Metric description="Number of Overridden Methods" name="NORM" value="0"/>
                        <Metric description="Number of Public Attributes" name="NPF" value="0"/>
                        <Metric description="Number of Public Methods" name="NPM" value="3"/>
                        <Metric description="Number of Static Attributes" name="NSF" value="0"/>
                        <Metric description="Number of Static Methods" name="NSM" value="0"/>
                        <Metric description="Public Methods Ratio" name="PMR" value="0.5"/>
                        <Metric description="Number of Public Methods Defined" name="PMd" value="3"/>
                        <Metric description="Number of Public Methods Inherited and Not Overridden" name="PMi" value="0"/>
                        <Metric description="Raw Total Lines of Code" name="RTLOC" value="99"/>
                        <Metric description="Specialization Index" name="SIX" value="0.0"/>
                        <Metric description="Total Lines of Code" name="TLOC" value="41"/>
                        <Metric description="Weighted methods per Class" name="WMC" value="9"/>
                    </Metrics>
                    <Methods>
                        <Method constructor="false" lineEnd="62" lineStart="30" name="protected void onCreate(Bundle savedInstanceState)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="1"/>
                                <Metric description="Nested Block Depth" name="NBD" value="3"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="1"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="13"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="2"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="81" lineStart="77" name="protected void onPause()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="4"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="72" lineStart="68" name="protected void onResume()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="4"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="105" lineStart="90" name="public boolean onTouchEvent(MotionEvent motionEvent)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="2.0"/>
                                <Metric description="Data Complexity" name="Di" value="2.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="2"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="3"/>
                                <Metric description="Nested Block Depth" name="NBD" value="3"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="1"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="2"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="9"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="3"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="117" lineStart="115" name="public void closeSpaceInvaders()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="113" lineStart="111" name="public void startSpaceInvaders(View view)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                    </Methods>
                </Class>
                <Class name="TetrisActivity" sourceFile="./app/src/main/java/com/example/myapplication/TetrisActivity.java">
                    <Metrics>
                        <Metric description="Attribute Hiding Factor" name="AHF" value="1.0"/>
                        <Metric description="Attribute Inheritance Factor" name="AIF" value="0.0"/>
                        <Metric description="Number of Attributes (All)" name="Aa" value="4"/>
                        <Metric description="Number of Attributes Defined" name="Ad" value="4"/>
                        <Metric description="Number of Attributes Inherited and Not Overridden" name="Ai" value="0"/>
                        <Metric description="Number of Attributes Inherited (Total)" name="Ait" value="0"/>
                        <Metric description="Number of Attributes Overridden" name="Ao" value="0"/>
                        <Metric description="Number of Public Attributes Defined" name="Av" value="4"/>
                        <Metric description="Class Relative System Complexity" name="ClRCi" value="0.8"/>
                        <Metric description="Class Total System Complexity" name="ClTCi" value="4.0"/>
                        <Metric description="Depth of Inheritance Tree" name="DIT" value="1"/>
                        <Metric description="Number of Hidden Methods Defined" name="HMd" value="1"/>
                        <Metric description="Number of Hidden Methods Inherited and Not Overridden" name="HMi" value="0"/>
                        <Metric description="Lack of Cohesion Methods (H-S)" name="LCOM*" value="0.9375"/>
                        <Metric description="Method Hiding Factor" name="MHF" value="0.8"/>
                        <Metric description="Method Inheritance Factor" name="MIF" value="0.0"/>
                        <Metric description="Number of Methods (All)" name="Ma" value="5"/>
                        <Metric description="Number of Methods Defined" name="Md" value="5"/>
                        <Metric description="Number of Methods Inherited and Not Overridden" name="Mi" value="0"/>
                        <Metric description="Number of Methods Inherited (Total)" name="Mit" value="0"/>
                        <Metric description="Number of Methods Overridden" name="Mo" value="0"/>
                        <Metric description="Number of Attributes" name="NF" value="4"/>
                        <Metric description="Number of Methods" name="NM" value="5"/>
                        <Metric description="Number of Methods Added to Inheritance" name="NMA" value="5"/>
                        <Metric description="Number of Inherited Methods" name="NMI" value="0"/>
                        <Metric description="Number of Ancestors" name="NOA" value="0"/>
                        <Metric description="Number of Children" name="NOCh" value="0"/>
                        <Metric description="Number of Descendants" name="NOD" value="0"/>
                        <Metric description="Number of Links" name="NOL" value="0"/>
                        <Metric description="Number of Parents" name="NOPa" value="0"/>
                        <Metric description="Number of Overridden Methods" name="NORM" value="0"/>
                        <Metric description="Number of Public Attributes" name="NPF" value="2"/>
                        <Metric description="Number of Public Methods" name="NPM" value="4"/>
                        <Metric description="Number of Static Attributes" name="NSF" value="2"/>
                        <Metric description="Number of Static Methods" name="NSM" value="0"/>
                        <Metric description="Public Methods Ratio" name="PMR" value="0.8"/>
                        <Metric description="Number of Public Methods Defined" name="PMd" value="4"/>
                        <Metric description="Number of Public Methods Inherited and Not Overridden" name="PMi" value="0"/>
                        <Metric description="Raw Total Lines of Code" name="RTLOC" value="49"/>
                        <Metric description="Specialization Index" name="SIX" value="0.0"/>
                        <Metric description="Total Lines of Code" name="TLOC" value="42"/>
                        <Metric description="Weighted methods per Class" name="WMC" value="5"/>
                    </Metrics>
                    <Methods>
                        <Method constructor="false" lineEnd="29" lineStart="23" name="protected void onCreate(Bundle savedInstanceState)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="6"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="63" lineStart="61" name="public void onExit(View v)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="59" lineStart="56" name="public void onMaps(View v)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="4"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="54" lineStart="49" name="public void onStart(View v)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="6"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="47" lineStart="31" name="public void readPreferences()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="2"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="17"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                    </Methods>
                </Class>
            </Classes>
        </Package>
        <Package name="pong">
            <Metrics>
                <Metric description="Abstractness" name="A" value="0.0"/>
                <Metric description="Class Categorical Relational Cohesion" name="CCRC" value="16.666666667"/>
                <Metric description="Afferent Coupling" name="Ca" value="1"/>
                <Metric description="Efferent Coupling" name="Ce" value="0"/>
                <Metric description="Normalized Distance from Main Sequence" name="DMS" value="1.0"/>
                <Metric description="Instability" name="I" value="0.0"/>
                <Metric description="Number of Classes" name="NOC" value="6"/>
                <Metric description="Number of Interfaces and Abstract Classes" name="NOI" value="0"/>
                <Metric description="Package Relative System Complexity" name="PkgRCi" value="1.368421053"/>
                <Metric description="Package Total System Complexity" name="PkgTCi" value="26.0"/>
                <Metric description="Total Lines of Code" name="TLOC" value="380"/>
            </Metrics>
            <Classes>
                <Class name="Background" sourceFile="./app/src/main/java/pong/Background.java">
                    <Metrics>
                        <Metric description="Attribute Hiding Factor" name="AHF" value="1.0"/>
                        <Metric description="Attribute Inheritance Factor" name="AIF" value="0.0"/>
                        <Metric description="Number of Attributes (All)" name="Aa" value="3"/>
                        <Metric description="Number of Attributes Defined" name="Ad" value="3"/>
                        <Metric description="Number of Attributes Inherited and Not Overridden" name="Ai" value="0"/>
                        <Metric description="Number of Attributes Inherited (Total)" name="Ait" value="0"/>
                        <Metric description="Number of Attributes Overridden" name="Ao" value="0"/>
                        <Metric description="Number of Public Attributes Defined" name="Av" value="3"/>
                        <Metric description="Class Relative System Complexity" name="ClRCi" value="4.0"/>
                        <Metric description="Class Total System Complexity" name="ClTCi" value="4.0"/>
                        <Metric description="Depth of Inheritance Tree" name="DIT" value="1"/>
                        <Metric description="Number of Hidden Methods Defined" name="HMd" value="1"/>
                        <Metric description="Number of Hidden Methods Inherited and Not Overridden" name="HMi" value="0"/>
                        <Metric description="Method Hiding Factor" name="MHF" value="0.0"/>
                        <Metric description="Method Inheritance Factor" name="MIF" value="0.0"/>
                        <Metric description="Number of Methods (All)" name="Ma" value="1"/>
                        <Metric description="Number of Methods Defined" name="Md" value="1"/>
                        <Metric description="Number of Methods Inherited and Not Overridden" name="Mi" value="0"/>
                        <Metric description="Number of Methods Inherited (Total)" name="Mit" value="0"/>
                        <Metric description="Number of Methods Overridden" name="Mo" value="0"/>
                        <Metric description="Number of Attributes" name="NF" value="2"/>
                        <Metric description="Number of Methods" name="NM" value="0"/>
                        <Metric description="Number of Methods Added to Inheritance" name="NMA" value="1"/>
                        <Metric description="Number of Inherited Methods" name="NMI" value="0"/>
                        <Metric description="Number of Ancestors" name="NOA" value="0"/>
                        <Metric description="Number of Children" name="NOCh" value="0"/>
                        <Metric description="Number of Descendants" name="NOD" value="0"/>
                        <Metric description="Number of Links" name="NOL" value="0"/>
                        <Metric description="Number of Parents" name="NOPa" value="0"/>
                        <Metric description="Number of Overridden Methods" name="NORM" value="0"/>
                        <Metric description="Number of Public Attributes" name="NPF" value="0"/>
                        <Metric description="Number of Public Methods" name="NPM" value="0"/>
                        <Metric description="Number of Static Attributes" name="NSF" value="0"/>
                        <Metric description="Number of Static Methods" name="NSM" value="0"/>
                        <Metric description="Public Methods Ratio" name="PMR" value="0.0"/>
                        <Metric description="Number of Public Methods Defined" name="PMd" value="0"/>
                        <Metric description="Number of Public Methods Inherited and Not Overridden" name="PMi" value="0"/>
                        <Metric description="Raw Total Lines of Code" name="RTLOC" value="9"/>
                        <Metric description="Specialization Index" name="SIX" value="0.0"/>
                        <Metric description="Total Lines of Code" name="TLOC" value="8"/>
                        <Metric description="Weighted methods per Class" name="WMC" value="1"/>
                    </Metrics>
                    <Methods>
                        <Method constructor="true" lineEnd="16" lineStart="13" name="Background Background(int screenX, int screenY, Resources res)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="4.0"/>
                                <Metric description="Data Complexity" name="Di" value="4.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="4"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="3"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="4"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                    </Methods>
                </Class>
                <Class name="Ball" sourceFile="./app/src/main/java/pong/Ball.java">
                    <Metrics>
                        <Metric description="Attribute Hiding Factor" name="AHF" value="1.0"/>
                        <Metric description="Attribute Inheritance Factor" name="AIF" value="0.0"/>
                        <Metric description="Number of Attributes (All)" name="Aa" value="7"/>
                        <Metric description="Number of Attributes Defined" name="Ad" value="7"/>
                        <Metric description="Number of Attributes Inherited and Not Overridden" name="Ai" value="0"/>
                        <Metric description="Number of Attributes Inherited (Total)" name="Ait" value="0"/>
                        <Metric description="Number of Attributes Overridden" name="Ao" value="0"/>
                        <Metric description="Number of Public Attributes Defined" name="Av" value="7"/>
                        <Metric description="Class Relative System Complexity" name="ClRCi" value="4.0"/>
                        <Metric description="Class Total System Complexity" name="ClTCi" value="4.0"/>
                        <Metric description="Depth of Inheritance Tree" name="DIT" value="1"/>
                        <Metric description="Number of Hidden Methods Defined" name="HMd" value="1"/>
                        <Metric description="Number of Hidden Methods Inherited and Not Overridden" name="HMi" value="0"/>
                        <Metric description="Method Hiding Factor" name="MHF" value="0.0"/>
                        <Metric description="Method Inheritance Factor" name="MIF" value="0.0"/>
                        <Metric description="Number of Methods (All)" name="Ma" value="1"/>
                        <Metric description="Number of Methods Defined" name="Md" value="1"/>
                        <Metric description="Number of Methods Inherited and Not Overridden" name="Mi" value="0"/>
                        <Metric description="Number of Methods Inherited (Total)" name="Mit" value="0"/>
                        <Metric description="Number of Methods Overridden" name="Mo" value="0"/>
                        <Metric description="Number of Attributes" name="NF" value="2"/>
                        <Metric description="Number of Methods" name="NM" value="0"/>
                        <Metric description="Number of Methods Added to Inheritance" name="NMA" value="1"/>
                        <Metric description="Number of Inherited Methods" name="NMI" value="0"/>
                        <Metric description="Number of Ancestors" name="NOA" value="0"/>
                        <Metric description="Number of Children" name="NOCh" value="0"/>
                        <Metric description="Number of Descendants" name="NOD" value="0"/>
                        <Metric description="Number of Links" name="NOL" value="0"/>
                        <Metric description="Number of Parents" name="NOPa" value="0"/>
                        <Metric description="Number of Overridden Methods" name="NORM" value="0"/>
                        <Metric description="Number of Public Attributes" name="NPF" value="0"/>
                        <Metric description="Number of Public Methods" name="NPM" value="0"/>
                        <Metric description="Number of Static Attributes" name="NSF" value="0"/>
                        <Metric description="Number of Static Methods" name="NSM" value="0"/>
                        <Metric description="Public Methods Ratio" name="PMR" value="0.0"/>
                        <Metric description="Number of Public Methods Defined" name="PMd" value="0"/>
                        <Metric description="Number of Public Methods Inherited and Not Overridden" name="PMi" value="0"/>
                        <Metric description="Raw Total Lines of Code" name="RTLOC" value="28"/>
                        <Metric description="Specialization Index" name="SIX" value="0.0"/>
                        <Metric description="Total Lines of Code" name="TLOC" value="20"/>
                        <Metric description="Weighted methods per Class" name="WMC" value="1"/>
                    </Metrics>
                    <Methods>
                        <Method constructor="true" lineEnd="38" lineStart="16" name="Ball Ball(int screenY, int screenX, Resources res)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="4.0"/>
                                <Metric description="Data Complexity" name="Di" value="4.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="4"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="6"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="6"/>
                                <Metric description="Number of Parameters" name="NOP" value="3"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="16"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                    </Methods>
                </Class>
                <Class name="GameActivity" sourceFile="./app/src/main/java/pong/GameActivity.java">
                    <Metrics>
                        <Metric description="Attribute Hiding Factor" name="AHF" value="0.5"/>
                        <Metric description="Attribute Inheritance Factor" name="AIF" value="0.0"/>
                        <Metric description="Number of Attributes (All)" name="Aa" value="2"/>
                        <Metric description="Number of Attributes Defined" name="Ad" value="2"/>
                        <Metric description="Number of Attributes Inherited and Not Overridden" name="Ai" value="0"/>
                        <Metric description="Number of Attributes Inherited (Total)" name="Ait" value="0"/>
                        <Metric description="Number of Attributes Overridden" name="Ao" value="0"/>
                        <Metric description="Number of Public Attributes Defined" name="Av" value="1"/>
                        <Metric description="Class Relative System Complexity" name="ClRCi" value="0.333333333"/>
                        <Metric description="Class Total System Complexity" name="ClTCi" value="1.0"/>
                        <Metric description="Depth of Inheritance Tree" name="DIT" value="1"/>
                        <Metric description="Number of Hidden Methods Defined" name="HMd" value="3"/>
                        <Metric description="Number of Hidden Methods Inherited and Not Overridden" name="HMi" value="0"/>
                        <Metric description="Lack of Cohesion Methods (H-S)" name="LCOM*" value="0.75"/>
                        <Metric description="Method Hiding Factor" name="MHF" value="0.0"/>
                        <Metric description="Method Inheritance Factor" name="MIF" value="0.0"/>
                        <Metric description="Number of Methods (All)" name="Ma" value="3"/>
                        <Metric description="Number of Methods Defined" name="Md" value="3"/>
                        <Metric description="Number of Methods Inherited and Not Overridden" name="Mi" value="0"/>
                        <Metric description="Number of Methods Inherited (Total)" name="Mit" value="0"/>
                        <Metric description="Number of Methods Overridden" name="Mo" value="0"/>
                        <Metric description="Number of Attributes" name="NF" value="2"/>
                        <Metric description="Number of Methods" name="NM" value="3"/>
                        <Metric description="Number of Methods Added to Inheritance" name="NMA" value="3"/>
                        <Metric description="Number of Inherited Methods" name="NMI" value="0"/>
                        <Metric description="Number of Ancestors" name="NOA" value="0"/>
                        <Metric description="Number of Children" name="NOCh" value="0"/>
                        <Metric description="Number of Descendants" name="NOD" value="0"/>
                        <Metric description="Number of Links" name="NOL" value="0"/>
                        <Metric description="Number of Parents" name="NOPa" value="0"/>
                        <Metric description="Number of Overridden Methods" name="NORM" value="0"/>
                        <Metric description="Number of Public Attributes" name="NPF" value="1"/>
                        <Metric description="Number of Public Methods" name="NPM" value="0"/>
                        <Metric description="Number of Static Attributes" name="NSF" value="1"/>
                        <Metric description="Number of Static Methods" name="NSM" value="0"/>
                        <Metric description="Public Methods Ratio" name="PMR" value="0.0"/>
                        <Metric description="Number of Public Methods Defined" name="PMd" value="0"/>
                        <Metric description="Number of Public Methods Inherited and Not Overridden" name="PMi" value="0"/>
                        <Metric description="Raw Total Lines of Code" name="RTLOC" value="45"/>
                        <Metric description="Specialization Index" name="SIX" value="0.0"/>
                        <Metric description="Total Lines of Code" name="TLOC" value="20"/>
                        <Metric description="Weighted methods per Class" name="WMC" value="3"/>
                    </Metrics>
                    <Methods>
                        <Method constructor="false" lineEnd="33" lineStart="21" name="protected void onCreate(Bundle savedInstanceState)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="8"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="43" lineStart="39" name="protected void onPause()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="4"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="53" lineStart="49" name="protected void onResume()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="4"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                    </Methods>
                </Class>
                <Class name="GameView" sourceFile="./app/src/main/java/pong/GameView.java">
                    <Metrics>
                        <Metric description="Attribute Hiding Factor" name="AHF" value="0.2"/>
                        <Metric description="Attribute Inheritance Factor" name="AIF" value="0.0"/>
                        <Metric description="Number of Attributes (All)" name="Aa" value="25"/>
                        <Metric description="Number of Attributes Defined" name="Ad" value="25"/>
                        <Metric description="Number of Attributes Inherited and Not Overridden" name="Ai" value="0"/>
                        <Metric description="Number of Attributes Inherited (Total)" name="Ait" value="0"/>
                        <Metric description="Number of Attributes Overridden" name="Ao" value="0"/>
                        <Metric description="Number of Public Attributes Defined" name="Av" value="5"/>
                        <Metric description="Class Relative System Complexity" name="ClRCi" value="0.636363636"/>
                        <Metric description="Class Total System Complexity" name="ClTCi" value="7.0"/>
                        <Metric description="Depth of Inheritance Tree" name="DIT" value="1"/>
                        <Metric description="Number of Hidden Methods Defined" name="HMd" value="3"/>
                        <Metric description="Number of Hidden Methods Inherited and Not Overridden" name="HMi" value="0"/>
                        <Metric description="Lack of Cohesion Methods (H-S)" name="LCOM*" value="0.84"/>
                        <Metric description="Method Hiding Factor" name="MHF" value="0.727272727"/>
                        <Metric description="Method Inheritance Factor" name="MIF" value="0.0"/>
                        <Metric description="Number of Methods (All)" name="Ma" value="11"/>
                        <Metric description="Number of Methods Defined" name="Md" value="11"/>
                        <Metric description="Number of Methods Inherited and Not Overridden" name="Mi" value="0"/>
                        <Metric description="Number of Methods Inherited (Total)" name="Mit" value="0"/>
                        <Metric description="Number of Methods Overridden" name="Mo" value="0"/>
                        <Metric description="Number of Attributes" name="NF" value="15"/>
                        <Metric description="Number of Methods" name="NM" value="10"/>
                        <Metric description="Number of Methods Added to Inheritance" name="NMA" value="11"/>
                        <Metric description="Number of Inherited Methods" name="NMI" value="0"/>
                        <Metric description="Number of Ancestors" name="NOA" value="0"/>
                        <Metric description="Number of Children" name="NOCh" value="0"/>
                        <Metric description="Number of Descendants" name="NOD" value="0"/>
                        <Metric description="Number of Links" name="NOL" value="0"/>
                        <Metric description="Number of Parents" name="NOPa" value="0"/>
                        <Metric description="Number of Overridden Methods" name="NORM" value="0"/>
                        <Metric description="Number of Public Attributes" name="NPF" value="1"/>
                        <Metric description="Number of Public Methods" name="NPM" value="7"/>
                        <Metric description="Number of Static Attributes" name="NSF" value="1"/>
                        <Metric description="Number of Static Methods" name="NSM" value="0"/>
                        <Metric description="Public Methods Ratio" name="PMR" value="0.727272727"/>
                        <Metric description="Number of Public Methods Defined" name="PMd" value="8"/>
                        <Metric description="Number of Public Methods Inherited and Not Overridden" name="PMi" value="0"/>
                        <Metric description="Raw Total Lines of Code" name="RTLOC" value="338"/>
                        <Metric description="Specialization Index" name="SIX" value="0.0"/>
                        <Metric description="Total Lines of Code" name="TLOC" value="267"/>
                        <Metric description="Weighted methods per Class" name="WMC" value="75"/>
                    </Metrics>
                    <Methods>
                        <Method constructor="false" lineEnd="281" lineStart="256" name="private void draw()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="7"/>
                                <Metric description="Nested Block Depth" name="NBD" value="2"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="7"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="24"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="2"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="294" lineStart="288" name="private void sleep()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="2"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="7"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="250" lineStart="119" name="private void update()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="138"/>
                                <Metric description="Nested Block Depth" name="NBD" value="7"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="122"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="16"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="140"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="59"/>
                            </Metrics>
                        </Method>
                        <Method constructor="true" lineEnd="78" lineStart="39" name="public GameView GameView(Context context, int screenX, int screenY)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="4.0"/>
                                <Metric description="Data Complexity" name="Di" value="4.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="4"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="21"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="21"/>
                                <Metric description="Number of Parameters" name="NOP" value="3"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="30"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="351" lineStart="328" name="public boolean onTouchEvent(MotionEvent event)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="2.0"/>
                                <Metric description="Data Complexity" name="Di" value="2.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="2"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="9"/>
                                <Metric description="Nested Block Depth" name="NBD" value="4"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="8"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="1"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="20"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="5"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="37" lineStart="35" name="public int getScreenY()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="317" lineStart="310" name="public void pause()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="2"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="8"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="304" lineStart="300" name="public void resume()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="5"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="109" lineStart="101" name="public void run()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="1"/>
                                <Metric description="Nested Block Depth" name="NBD" value="2"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="1"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="7"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="2"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="86" lineStart="84" name="public void startMp3()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="94" lineStart="92" name="public void startMp4()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                    </Methods>
                </Class>
                <Class name="Paddle" sourceFile="./app/src/main/java/pong/Paddle.java">
                    <Metrics>
                        <Metric description="Attribute Hiding Factor" name="AHF" value="1.0"/>
                        <Metric description="Attribute Inheritance Factor" name="AIF" value="0.0"/>
                        <Metric description="Number of Attributes (All)" name="Aa" value="6"/>
                        <Metric description="Number of Attributes Defined" name="Ad" value="6"/>
                        <Metric description="Number of Attributes Inherited and Not Overridden" name="Ai" value="0"/>
                        <Metric description="Number of Attributes Inherited (Total)" name="Ait" value="0"/>
                        <Metric description="Number of Attributes Overridden" name="Ao" value="0"/>
                        <Metric description="Number of Public Attributes Defined" name="Av" value="6"/>
                        <Metric description="Class Relative System Complexity" name="ClRCi" value="5.0"/>
                        <Metric description="Class Total System Complexity" name="ClTCi" value="5.0"/>
                        <Metric description="Depth of Inheritance Tree" name="DIT" value="1"/>
                        <Metric description="Number of Hidden Methods Defined" name="HMd" value="1"/>
                        <Metric description="Number of Hidden Methods Inherited and Not Overridden" name="HMi" value="0"/>
                        <Metric description="Method Hiding Factor" name="MHF" value="0.0"/>
                        <Metric description="Method Inheritance Factor" name="MIF" value="0.0"/>
                        <Metric description="Number of Methods (All)" name="Ma" value="1"/>
                        <Metric description="Number of Methods Defined" name="Md" value="1"/>
                        <Metric description="Number of Methods Inherited and Not Overridden" name="Mi" value="0"/>
                        <Metric description="Number of Methods Inherited (Total)" name="Mit" value="0"/>
                        <Metric description="Number of Methods Overridden" name="Mo" value="0"/>
                        <Metric description="Number of Attributes" name="NF" value="2"/>
                        <Metric description="Number of Methods" name="NM" value="0"/>
                        <Metric description="Number of Methods Added to Inheritance" name="NMA" value="1"/>
                        <Metric description="Number of Inherited Methods" name="NMI" value="0"/>
                        <Metric description="Number of Ancestors" name="NOA" value="0"/>
                        <Metric description="Number of Children" name="NOCh" value="0"/>
                        <Metric description="Number of Descendants" name="NOD" value="0"/>
                        <Metric description="Number of Links" name="NOL" value="0"/>
                        <Metric description="Number of Parents" name="NOPa" value="0"/>
                        <Metric description="Number of Overridden Methods" name="NORM" value="0"/>
                        <Metric description="Number of Public Attributes" name="NPF" value="0"/>
                        <Metric description="Number of Public Methods" name="NPM" value="0"/>
                        <Metric description="Number of Static Attributes" name="NSF" value="0"/>
                        <Metric description="Number of Static Methods" name="NSM" value="0"/>
                        <Metric description="Public Methods Ratio" name="PMR" value="0.0"/>
                        <Metric description="Number of Public Methods Defined" name="PMd" value="0"/>
                        <Metric description="Number of Public Methods Inherited and Not Overridden" name="PMi" value="0"/>
                        <Metric description="Raw Total Lines of Code" name="RTLOC" value="30"/>
                        <Metric description="Specialization Index" name="SIX" value="0.0"/>
                        <Metric description="Total Lines of Code" name="TLOC" value="21"/>
                        <Metric description="Weighted methods per Class" name="WMC" value="1"/>
                    </Metrics>
                    <Methods>
                        <Method constructor="true" lineEnd="40" lineStart="16" name="Paddle Paddle(int screenY, Resources res, int x, int y)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="5.0"/>
                                <Metric description="Data Complexity" name="Di" value="5.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="5"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="4"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="17"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                    </Methods>
                </Class>
                <Class name="ShadowBall" sourceFile="./app/src/main/java/pong/ShadowBall.java">
                    <Metrics>
                        <Metric description="Attribute Hiding Factor" name="AHF" value="1.0"/>
                        <Metric description="Attribute Inheritance Factor" name="AIF" value="0.0"/>
                        <Metric description="Number of Attributes (All)" name="Aa" value="9"/>
                        <Metric description="Number of Attributes Defined" name="Ad" value="9"/>
                        <Metric description="Number of Attributes Inherited and Not Overridden" name="Ai" value="0"/>
                        <Metric description="Number of Attributes Inherited (Total)" name="Ait" value="0"/>
                        <Metric description="Number of Attributes Overridden" name="Ao" value="0"/>
                        <Metric description="Number of Public Attributes Defined" name="Av" value="9"/>
                        <Metric description="Class Relative System Complexity" name="ClRCi" value="2.5"/>
                        <Metric description="Class Total System Complexity" name="ClTCi" value="5.0"/>
                        <Metric description="Depth of Inheritance Tree" name="DIT" value="1"/>
                        <Metric description="Number of Hidden Methods Defined" name="HMd" value="1"/>
                        <Metric description="Number of Hidden Methods Inherited and Not Overridden" name="HMi" value="0"/>
                        <Metric description="Lack of Cohesion Methods (H-S)" name="LCOM*" value="0.777777778"/>
                        <Metric description="Method Hiding Factor" name="MHF" value="0.5"/>
                        <Metric description="Method Inheritance Factor" name="MIF" value="0.0"/>
                        <Metric description="Number of Methods (All)" name="Ma" value="2"/>
                        <Metric description="Number of Methods Defined" name="Md" value="2"/>
                        <Metric description="Number of Methods Inherited and Not Overridden" name="Mi" value="0"/>
                        <Metric description="Number of Methods Inherited (Total)" name="Mit" value="0"/>
                        <Metric description="Number of Methods Overridden" name="Mo" value="0"/>
                        <Metric description="Number of Attributes" name="NF" value="4"/>
                        <Metric description="Number of Methods" name="NM" value="1"/>
                        <Metric description="Number of Methods Added to Inheritance" name="NMA" value="2"/>
                        <Metric description="Number of Inherited Methods" name="NMI" value="0"/>
                        <Metric description="Number of Ancestors" name="NOA" value="0"/>
                        <Metric description="Number of Children" name="NOCh" value="0"/>
                        <Metric description="Number of Descendants" name="NOD" value="0"/>
                        <Metric description="Number of Links" name="NOL" value="1"/>
                        <Metric description="Number of Parents" name="NOPa" value="0"/>
                        <Metric description="Number of Overridden Methods" name="NORM" value="0"/>
                        <Metric description="Number of Public Attributes" name="NPF" value="1"/>
                        <Metric description="Number of Public Methods" name="NPM" value="1"/>
                        <Metric description="Number of Static Attributes" name="NSF" value="1"/>
                        <Metric description="Number of Static Methods" name="NSM" value="0"/>
                        <Metric description="Public Methods Ratio" name="PMR" value="0.5"/>
                        <Metric description="Number of Public Methods Defined" name="PMd" value="1"/>
                        <Metric description="Number of Public Methods Inherited and Not Overridden" name="PMi" value="0"/>
                        <Metric description="Raw Total Lines of Code" name="RTLOC" value="60"/>
                        <Metric description="Specialization Index" name="SIX" value="0.0"/>
                        <Metric description="Total Lines of Code" name="TLOC" value="44"/>
                        <Metric description="Weighted methods per Class" name="WMC" value="5"/>
                    </Metrics>
                    <Methods>
                        <Method constructor="true" lineEnd="40" lineStart="18" name="ShadowBall ShadowBall(int screenY, int screenX, Resources res)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="4.0"/>
                                <Metric description="Data Complexity" name="Di" value="4.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="4"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="6"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="6"/>
                                <Metric description="Number of Parameters" name="NOP" value="3"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="16"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="70" lineStart="47" name="public void fade(Ball ball)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="6"/>
                                <Metric description="Nested Block Depth" name="NBD" value="3"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="6"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="22"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="4"/>
                            </Metrics>
                        </Method>
                    </Methods>
                </Class>
            </Classes>
        </Package>
        <Package name="snake">
            <Metrics>
                <Metric description="Abstractness" name="A" value="0.0"/>
                <Metric description="Class Categorical Relational Cohesion" name="CCRC" value="16.666666667"/>
                <Metric description="Afferent Coupling" name="Ca" value="0"/>
                <Metric description="Efferent Coupling" name="Ce" value="1"/>
                <Metric description="Normalized Distance from Main Sequence" name="DMS" value="0.0"/>
                <Metric description="Instability" name="I" value="1.0"/>
                <Metric description="Number of Classes" name="NOC" value="6"/>
                <Metric description="Number of Interfaces and Abstract Classes" name="NOI" value="0"/>
                <Metric description="Package Relative System Complexity" name="PkgRCi" value="47.641752577"/>
                <Metric description="Package Total System Complexity" name="PkgTCi" value="4621.25"/>
                <Metric description="Total Lines of Code" name="TLOC" value="643"/>
            </Metrics>
            <Classes>
                <Class name="Constants" sourceFile="./app/src/main/java/snake/Constants.java">
                    <Metrics>
                        <Metric description="Attribute Hiding Factor" name="AHF" value="1.0"/>
                        <Metric description="Attribute Inheritance Factor" name="AIF" value="0.0"/>
                        <Metric description="Number of Attributes (All)" name="Aa" value="2"/>
                        <Metric description="Number of Attributes Defined" name="Ad" value="2"/>
                        <Metric description="Number of Attributes Inherited and Not Overridden" name="Ai" value="0"/>
                        <Metric description="Number of Attributes Inherited (Total)" name="Ait" value="0"/>
                        <Metric description="Number of Attributes Overridden" name="Ao" value="0"/>
                        <Metric description="Number of Public Attributes Defined" name="Av" value="2"/>
                        <Metric description="Depth of Inheritance Tree" name="DIT" value="1"/>
                        <Metric description="Number of Hidden Methods Defined" name="HMd" value="0"/>
                        <Metric description="Number of Hidden Methods Inherited and Not Overridden" name="HMi" value="0"/>
                        <Metric description="Lack of Cohesion Methods (H-S)" name="LCOM*" value="0.0"/>
                        <Metric description="Number of Methods (All)" name="Ma" value="0"/>
                        <Metric description="Number of Methods Defined" name="Md" value="0"/>
                        <Metric description="Number of Methods Inherited and Not Overridden" name="Mi" value="0"/>
                        <Metric description="Number of Methods Inherited (Total)" name="Mit" value="0"/>
                        <Metric description="Number of Methods Overridden" name="Mo" value="0"/>
                        <Metric description="Number of Attributes" name="NF" value="2"/>
                        <Metric description="Number of Methods" name="NM" value="0"/>
                        <Metric description="Number of Methods Added to Inheritance" name="NMA" value="0"/>
                        <Metric description="Number of Inherited Methods" name="NMI" value="0"/>
                        <Metric description="Number of Ancestors" name="NOA" value="0"/>
                        <Metric description="Number of Children" name="NOCh" value="0"/>
                        <Metric description="Number of Descendants" name="NOD" value="0"/>
                        <Metric description="Number of Links" name="NOL" value="0"/>
                        <Metric description="Number of Parents" name="NOPa" value="0"/>
                        <Metric description="Number of Overridden Methods" name="NORM" value="0"/>
                        <Metric description="Number of Public Attributes" name="NPF" value="2"/>
                        <Metric description="Number of Public Methods" name="NPM" value="0"/>
                        <Metric description="Number of Static Attributes" name="NSF" value="2"/>
                        <Metric description="Number of Static Methods" name="NSM" value="0"/>
                        <Metric description="Number of Public Methods Defined" name="PMd" value="0"/>
                        <Metric description="Number of Public Methods Inherited and Not Overridden" name="PMi" value="0"/>
                        <Metric description="Raw Total Lines of Code" name="RTLOC" value="4"/>
                        <Metric description="Total Lines of Code" name="TLOC" value="4"/>
                        <Metric description="Weighted methods per Class" name="WMC" value="0"/>
                    </Metrics>
                    <Methods/>
                </Class>
                <Class name="Food" sourceFile="./app/src/main/java/snake/Food.java">
                    <Metrics>
                        <Metric description="Attribute Hiding Factor" name="AHF" value="0.0"/>
                        <Metric description="Attribute Inheritance Factor" name="AIF" value="0.0"/>
                        <Metric description="Number of Attributes (All)" name="Aa" value="4"/>
                        <Metric description="Number of Attributes Defined" name="Ad" value="4"/>
                        <Metric description="Number of Attributes Inherited and Not Overridden" name="Ai" value="0"/>
                        <Metric description="Number of Attributes Inherited (Total)" name="Ait" value="0"/>
                        <Metric description="Number of Attributes Overridden" name="Ao" value="0"/>
                        <Metric description="Number of Public Attributes Defined" name="Av" value="0"/>
                        <Metric description="Class Relative System Complexity" name="ClRCi" value="1.363636364"/>
                        <Metric description="Class Total System Complexity" name="ClTCi" value="15.0"/>
                        <Metric description="Depth of Inheritance Tree" name="DIT" value="1"/>
                        <Metric description="Number of Hidden Methods Defined" name="HMd" value="0"/>
                        <Metric description="Number of Hidden Methods Inherited and Not Overridden" name="HMi" value="0"/>
                        <Metric description="Lack of Cohesion Methods (H-S)" name="LCOM*" value="0.675"/>
                        <Metric description="Method Hiding Factor" name="MHF" value="1.0"/>
                        <Metric description="Method Inheritance Factor" name="MIF" value="0.0"/>
                        <Metric description="Number of Methods (All)" name="Ma" value="11"/>
                        <Metric description="Number of Methods Defined" name="Md" value="11"/>
                        <Metric description="Number of Methods Inherited and Not Overridden" name="Mi" value="0"/>
                        <Metric description="Number of Methods Inherited (Total)" name="Mit" value="0"/>
                        <Metric description="Number of Methods Overridden" name="Mo" value="0"/>
                        <Metric description="Number of Attributes" name="NF" value="3"/>
                        <Metric description="Number of Methods" name="NM" value="10"/>
                        <Metric description="Number of Methods Added to Inheritance" name="NMA" value="11"/>
                        <Metric description="Number of Inherited Methods" name="NMI" value="0"/>
                        <Metric description="Number of Ancestors" name="NOA" value="0"/>
                        <Metric description="Number of Children" name="NOCh" value="0"/>
                        <Metric description="Number of Descendants" name="NOD" value="0"/>
                        <Metric description="Number of Links" name="NOL" value="0"/>
                        <Metric description="Number of Parents" name="NOPa" value="0"/>
                        <Metric description="Number of Overridden Methods" name="NORM" value="0"/>
                        <Metric description="Number of Public Attributes" name="NPF" value="0"/>
                        <Metric description="Number of Public Methods" name="NPM" value="10"/>
                        <Metric description="Number of Static Attributes" name="NSF" value="0"/>
                        <Metric description="Number of Static Methods" name="NSM" value="0"/>
                        <Metric description="Public Methods Ratio" name="PMR" value="1.0"/>
                        <Metric description="Number of Public Methods Defined" name="PMd" value="11"/>
                        <Metric description="Number of Public Methods Inherited and Not Overridden" name="PMi" value="0"/>
                        <Metric description="Raw Total Lines of Code" name="RTLOC" value="52"/>
                        <Metric description="Specialization Index" name="SIX" value="0.0"/>
                        <Metric description="Total Lines of Code" name="TLOC" value="41"/>
                        <Metric description="Weighted methods per Class" name="WMC" value="11"/>
                    </Metrics>
                    <Methods>
                        <Method constructor="false" lineEnd="20" lineStart="18" name="public Bitmap getBm()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="true" lineEnd="16" lineStart="12" name="public Food Food(Bitmap bm, int x, int y)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="4.0"/>
                                <Metric description="Data Complexity" name="Di" value="4.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="4"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="3"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="5"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="44" lineStart="42" name="public Rect getRectangle()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="2"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="2"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="28" lineStart="26" name="public int getX()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="36" lineStart="34" name="public int getY()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="52" lineStart="50" name="public void draw(Canvas canvas)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="57" lineStart="54" name="public void reset(int nx, int ny)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="2.0"/>
                                <Metric description="Data Complexity" name="Di" value="2.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="2"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="2"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="4"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="24" lineStart="22" name="public void setBm(Bitmap bm)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="48" lineStart="46" name="public void setRectangle(Rect rectangle)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="32" lineStart="30" name="public void setX(int x)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="40" lineStart="38" name="public void setY(int y)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                    </Methods>
                </Class>
                <Class name="GameView" sourceFile="./app/src/main/java/snake/GameView.java">
                    <Metrics>
                        <Metric description="Attribute Hiding Factor" name="AHF" value="0.137931034"/>
                        <Metric description="Attribute Inheritance Factor" name="AIF" value="0.0"/>
                        <Metric description="Number of Attributes (All)" name="Aa" value="29"/>
                        <Metric description="Number of Attributes Defined" name="Ad" value="29"/>
                        <Metric description="Number of Attributes Inherited and Not Overridden" name="Ai" value="0"/>
                        <Metric description="Number of Attributes Inherited (Total)" name="Ait" value="0"/>
                        <Metric description="Number of Attributes Overridden" name="Ao" value="0"/>
                        <Metric description="Number of Public Attributes Defined" name="Av" value="4"/>
                        <Metric description="Class Relative System Complexity" name="ClRCi" value="1.142857143"/>
                        <Metric description="Class Total System Complexity" name="ClTCi" value="8.0"/>
                        <Metric description="Depth of Inheritance Tree" name="DIT" value="1"/>
                        <Metric description="Number of Hidden Methods Defined" name="HMd" value="1"/>
                        <Metric description="Number of Hidden Methods Inherited and Not Overridden" name="HMi" value="0"/>
                        <Metric description="Lack of Cohesion Methods (H-S)" name="LCOM*" value="0.816091954"/>
                        <Metric description="Method Hiding Factor" name="MHF" value="0.857142857"/>
                        <Metric description="Method Inheritance Factor" name="MIF" value="0.0"/>
                        <Metric description="Number of Methods (All)" name="Ma" value="7"/>
                        <Metric description="Number of Methods Defined" name="Md" value="7"/>
                        <Metric description="Number of Methods Inherited and Not Overridden" name="Mi" value="0"/>
                        <Metric description="Number of Methods Inherited (Total)" name="Mit" value="0"/>
                        <Metric description="Number of Methods Overridden" name="Mo" value="0"/>
                        <Metric description="Number of Attributes" name="NF" value="18"/>
                        <Metric description="Number of Methods" name="NM" value="6"/>
                        <Metric description="Number of Methods Added to Inheritance" name="NMA" value="7"/>
                        <Metric description="Number of Inherited Methods" name="NMI" value="0"/>
                        <Metric description="Number of Ancestors" name="NOA" value="0"/>
                        <Metric description="Number of Children" name="NOCh" value="0"/>
                        <Metric description="Number of Descendants" name="NOD" value="0"/>
                        <Metric description="Number of Links" name="NOL" value="0"/>
                        <Metric description="Number of Parents" name="NOPa" value="0"/>
                        <Metric description="Number of Overridden Methods" name="NORM" value="0"/>
                        <Metric description="Number of Public Attributes" name="NPF" value="3"/>
                        <Metric description="Number of Public Methods" name="NPM" value="5"/>
                        <Metric description="Number of Static Attributes" name="NSF" value="3"/>
                        <Metric description="Number of Static Methods" name="NSM" value="0"/>
                        <Metric description="Public Methods Ratio" name="PMR" value="0.857142857"/>
                        <Metric description="Number of Public Methods Defined" name="PMd" value="6"/>
                        <Metric description="Number of Public Methods Inherited and Not Overridden" name="PMi" value="0"/>
                        <Metric description="Raw Total Lines of Code" name="RTLOC" value="287"/>
                        <Metric description="Specialization Index" name="SIX" value="0.0"/>
                        <Metric description="Total Lines of Code" name="TLOC" value="218"/>
                        <Metric description="Weighted methods per Class" name="WMC" value="42"/>
                    </Metrics>
                    <Methods>
                        <Method constructor="false" lineEnd="263" lineStart="255" name="private void gameOver()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="3"/>
                                <Metric description="Nested Block Depth" name="NBD" value="2"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="2"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="1"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="9"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="2"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="295" lineStart="287" name="public Bitmap randomFoodImage()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="8"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="true" lineEnd="116" lineStart="56" name="public GameView GameView(Context context, @Nullable AttributeSet attrs)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="3.0"/>
                                <Metric description="Data Complexity" name="Di" value="3.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="3"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="19"/>
                                <Metric description="Nested Block Depth" name="NBD" value="3"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="14"/>
                                <Metric description="Number of Parameters" name="NOP" value="2"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="5"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="38"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="4"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="175" lineStart="125" name="public boolean onTouchEvent(MotionEvent event)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="2.0"/>
                                <Metric description="Data Complexity" name="Di" value="2.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="2"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="28"/>
                                <Metric description="Nested Block Depth" name="NBD" value="8"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="21"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="7"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="50"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="12"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="285" lineStart="265" name="public int[] randomFood()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="13"/>
                                <Metric description="Nested Block Depth" name="NBD" value="4"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="9"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="4"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="20"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="4"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="253" lineStart="181" name="public void draw(Canvas canvas)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="31"/>
                                <Metric description="Nested Block Depth" name="NBD" value="5"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="20"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="11"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="63"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="16"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="311" lineStart="301" name="public void reset()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="16"/>
                                <Metric description="Nested Block Depth" name="NBD" value="3"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="12"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="4"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="10"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="3"/>
                            </Metrics>
                        </Method>
                    </Methods>
                </Class>
                <Class name="Grass" sourceFile="./app/src/main/java/snake/Grass.java">
                    <Metrics>
                        <Metric description="Attribute Hiding Factor" name="AHF" value="0.0"/>
                        <Metric description="Attribute Inheritance Factor" name="AIF" value="0.0"/>
                        <Metric description="Number of Attributes (All)" name="Aa" value="5"/>
                        <Metric description="Number of Attributes Defined" name="Ad" value="5"/>
                        <Metric description="Number of Attributes Inherited and Not Overridden" name="Ai" value="0"/>
                        <Metric description="Number of Attributes Inherited (Total)" name="Ait" value="0"/>
                        <Metric description="Number of Attributes Overridden" name="Ao" value="0"/>
                        <Metric description="Number of Public Attributes Defined" name="Av" value="0"/>
                        <Metric description="Class Relative System Complexity" name="ClRCi" value="1.454545455"/>
                        <Metric description="Class Total System Complexity" name="ClTCi" value="16.0"/>
                        <Metric description="Depth of Inheritance Tree" name="DIT" value="1"/>
                        <Metric description="Number of Hidden Methods Defined" name="HMd" value="0"/>
                        <Metric description="Number of Hidden Methods Inherited and Not Overridden" name="HMi" value="0"/>
                        <Metric description="Lack of Cohesion Methods (H-S)" name="LCOM*" value="0.8"/>
                        <Metric description="Method Hiding Factor" name="MHF" value="1.0"/>
                        <Metric description="Method Inheritance Factor" name="MIF" value="0.0"/>
                        <Metric description="Number of Methods (All)" name="Ma" value="11"/>
                        <Metric description="Number of Methods Defined" name="Md" value="11"/>
                        <Metric description="Number of Methods Inherited and Not Overridden" name="Mi" value="0"/>
                        <Metric description="Number of Methods Inherited (Total)" name="Mit" value="0"/>
                        <Metric description="Number of Methods Overridden" name="Mo" value="0"/>
                        <Metric description="Number of Attributes" name="NF" value="2"/>
                        <Metric description="Number of Methods" name="NM" value="10"/>
                        <Metric description="Number of Methods Added to Inheritance" name="NMA" value="11"/>
                        <Metric description="Number of Inherited Methods" name="NMI" value="0"/>
                        <Metric description="Number of Ancestors" name="NOA" value="0"/>
                        <Metric description="Number of Children" name="NOCh" value="0"/>
                        <Metric description="Number of Descendants" name="NOD" value="0"/>
                        <Metric description="Number of Links" name="NOL" value="0"/>
                        <Metric description="Number of Parents" name="NOPa" value="0"/>
                        <Metric description="Number of Overridden Methods" name="NORM" value="0"/>
                        <Metric description="Number of Public Attributes" name="NPF" value="0"/>
                        <Metric description="Number of Public Methods" name="NPM" value="10"/>
                        <Metric description="Number of Static Attributes" name="NSF" value="0"/>
                        <Metric description="Number of Static Methods" name="NSM" value="0"/>
                        <Metric description="Public Methods Ratio" name="PMR" value="1.0"/>
                        <Metric description="Number of Public Methods Defined" name="PMd" value="11"/>
                        <Metric description="Number of Public Methods Inherited and Not Overridden" name="PMi" value="0"/>
                        <Metric description="Raw Total Lines of Code" name="RTLOC" value="52"/>
                        <Metric description="Specialization Index" name="SIX" value="0.0"/>
                        <Metric description="Total Lines of Code" name="TLOC" value="41"/>
                        <Metric description="Weighted methods per Class" name="WMC" value="11"/>
                    </Metrics>
                    <Methods>
                        <Method constructor="false" lineEnd="19" lineStart="17" name="public Bitmap getBm()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="true" lineEnd="15" lineStart="9" name="public Grass Grass(Bitmap bm, int x, int y, int width, int height)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="6.0"/>
                                <Metric description="Data Complexity" name="Di" value="6.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="6"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="5"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="7"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="51" lineStart="49" name="public int getHeight()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="43" lineStart="41" name="public int getWidth()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="27" lineStart="25" name="public int getX()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="35" lineStart="33" name="public int getY()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="23" lineStart="21" name="public void setBm(Bitmap bm)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="55" lineStart="53" name="public void setHeight(int height)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="47" lineStart="45" name="public void setWidth(int width)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="31" lineStart="29" name="public void setX(int x)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="39" lineStart="37" name="public void setY(int y)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                    </Methods>
                </Class>
                <Class name="PartSnake" sourceFile="./app/src/main/java/snake/PartSnake.java">
                    <Metrics>
                        <Metric description="Attribute Hiding Factor" name="AHF" value="0.0"/>
                        <Metric description="Attribute Inheritance Factor" name="AIF" value="0.0"/>
                        <Metric description="Number of Attributes (All)" name="Aa" value="8"/>
                        <Metric description="Number of Attributes Defined" name="Ad" value="8"/>
                        <Metric description="Number of Attributes Inherited and Not Overridden" name="Ai" value="0"/>
                        <Metric description="Number of Attributes Inherited (Total)" name="Ait" value="0"/>
                        <Metric description="Number of Attributes Overridden" name="Ao" value="0"/>
                        <Metric description="Number of Public Attributes Defined" name="Av" value="0"/>
                        <Metric description="Class Relative System Complexity" name="ClRCi" value="1.176470588"/>
                        <Metric description="Class Total System Complexity" name="ClTCi" value="20.0"/>
                        <Metric description="Depth of Inheritance Tree" name="DIT" value="1"/>
                        <Metric description="Number of Hidden Methods Defined" name="HMd" value="0"/>
                        <Metric description="Number of Hidden Methods Inherited and Not Overridden" name="HMi" value="0"/>
                        <Metric description="Lack of Cohesion Methods (H-S)" name="LCOM*" value="0.875"/>
                        <Metric description="Method Hiding Factor" name="MHF" value="1.0"/>
                        <Metric description="Method Inheritance Factor" name="MIF" value="0.0"/>
                        <Metric description="Number of Methods (All)" name="Ma" value="17"/>
                        <Metric description="Number of Methods Defined" name="Md" value="17"/>
                        <Metric description="Number of Methods Inherited and Not Overridden" name="Mi" value="0"/>
                        <Metric description="Number of Methods Inherited (Total)" name="Mit" value="0"/>
                        <Metric description="Number of Methods Overridden" name="Mo" value="0"/>
                        <Metric description="Number of Attributes" name="NF" value="3"/>
                        <Metric description="Number of Methods" name="NM" value="16"/>
                        <Metric description="Number of Methods Added to Inheritance" name="NMA" value="17"/>
                        <Metric description="Number of Inherited Methods" name="NMI" value="0"/>
                        <Metric description="Number of Ancestors" name="NOA" value="0"/>
                        <Metric description="Number of Children" name="NOCh" value="0"/>
                        <Metric description="Number of Descendants" name="NOD" value="0"/>
                        <Metric description="Number of Links" name="NOL" value="0"/>
                        <Metric description="Number of Parents" name="NOPa" value="0"/>
                        <Metric description="Number of Overridden Methods" name="NORM" value="0"/>
                        <Metric description="Number of Public Attributes" name="NPF" value="0"/>
                        <Metric description="Number of Public Methods" name="NPM" value="16"/>
                        <Metric description="Number of Static Attributes" name="NSF" value="0"/>
                        <Metric description="Number of Static Methods" name="NSM" value="0"/>
                        <Metric description="Public Methods Ratio" name="PMR" value="1.0"/>
                        <Metric description="Number of Public Methods Defined" name="PMd" value="17"/>
                        <Metric description="Number of Public Methods Inherited and Not Overridden" name="PMi" value="0"/>
                        <Metric description="Raw Total Lines of Code" name="RTLOC" value="75"/>
                        <Metric description="Specialization Index" name="SIX" value="0.0"/>
                        <Metric description="Total Lines of Code" name="TLOC" value="58"/>
                        <Metric description="Weighted methods per Class" name="WMC" value="17"/>
                    </Metrics>
                    <Methods>
                        <Method constructor="false" lineEnd="19" lineStart="17" name="public Bitmap getBm()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="5"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="true" lineEnd="15" lineStart="11" name="public PartSnake PartSnake(Bitmap bm, int x, int y)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="4.0"/>
                                <Metric description="Data Complexity" name="Di" value="4.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="4"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="3"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="5"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="43" lineStart="41" name="public Rect getBody()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="27"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="2"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="2"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="59" lineStart="57" name="public Rect getBottom()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="7"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="6"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="6"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="67" lineStart="65" name="public Rect getLeft()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="7"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="4"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="4"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="75" lineStart="73" name="public Rect getRight()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="7"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="8"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="8"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="51" lineStart="49" name="public Rect getTop()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="6"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="4"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="4"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="27" lineStart="25" name="public int getX()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="8"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="35" lineStart="33" name="public int getY()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="8"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="23" lineStart="21" name="public void setBm(Bitmap bm)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="47" lineStart="45" name="public void setBody(Rect body)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="63" lineStart="61" name="public void setBottom(Rect bottom)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="71" lineStart="69" name="public void setLeft(Rect left)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="79" lineStart="77" name="public void setRight(Rect right)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="55" lineStart="53" name="public void setTop(Rect top)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="31" lineStart="29" name="public void setX(int x)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="3"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="39" lineStart="37" name="public void setY(int y)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="3"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                    </Methods>
                </Class>
                <Class name="Snake" sourceFile="./app/src/main/java/snake/Snake.java">
                    <Metrics>
                        <Metric description="Attribute Hiding Factor" name="AHF" value="0.0"/>
                        <Metric description="Attribute Inheritance Factor" name="AIF" value="0.0"/>
                        <Metric description="Number of Attributes (All)" name="Aa" value="23"/>
                        <Metric description="Number of Attributes Defined" name="Ad" value="23"/>
                        <Metric description="Number of Attributes Inherited and Not Overridden" name="Ai" value="0"/>
                        <Metric description="Number of Attributes Inherited (Total)" name="Ait" value="0"/>
                        <Metric description="Number of Attributes Overridden" name="Ao" value="0"/>
                        <Metric description="Number of Public Attributes Defined" name="Av" value="0"/>
                        <Metric description="Class Relative System Complexity" name="ClRCi" value="89.455882353"/>
                        <Metric description="Class Total System Complexity" name="ClTCi" value="4562.25"/>
                        <Metric description="Depth of Inheritance Tree" name="DIT" value="1"/>
                        <Metric description="Number of Hidden Methods Defined" name="HMd" value="0"/>
                        <Metric description="Number of Hidden Methods Inherited and Not Overridden" name="HMi" value="0"/>
                        <Metric description="Lack of Cohesion Methods (H-S)" name="LCOM*" value="0.935652174"/>
                        <Metric description="Method Hiding Factor" name="MHF" value="1.0"/>
                        <Metric description="Method Inheritance Factor" name="MIF" value="0.0"/>
                        <Metric description="Number of Methods (All)" name="Ma" value="51"/>
                        <Metric description="Number of Methods Defined" name="Md" value="51"/>
                        <Metric description="Number of Methods Inherited and Not Overridden" name="Mi" value="0"/>
                        <Metric description="Number of Methods Inherited (Total)" name="Mit" value="0"/>
                        <Metric description="Number of Methods Overridden" name="Mo" value="0"/>
                        <Metric description="Number of Attributes" name="NF" value="4"/>
                        <Metric description="Number of Methods" name="NM" value="50"/>
                        <Metric description="Number of Methods Added to Inheritance" name="NMA" value="51"/>
                        <Metric description="Number of Inherited Methods" name="NMI" value="0"/>
                        <Metric description="Number of Ancestors" name="NOA" value="0"/>
                        <Metric description="Number of Children" name="NOCh" value="0"/>
                        <Metric description="Number of Descendants" name="NOD" value="0"/>
                        <Metric description="Number of Links" name="NOL" value="1"/>
                        <Metric description="Number of Parents" name="NOPa" value="0"/>
                        <Metric description="Number of Overridden Methods" name="NORM" value="0"/>
                        <Metric description="Number of Public Attributes" name="NPF" value="0"/>
                        <Metric description="Number of Public Methods" name="NPM" value="50"/>
                        <Metric description="Number of Static Attributes" name="NSF" value="0"/>
                        <Metric description="Number of Static Methods" name="NSM" value="0"/>
                        <Metric description="Public Methods Ratio" name="PMR" value="1.0"/>
                        <Metric description="Number of Public Methods Defined" name="PMd" value="51"/>
                        <Metric description="Number of Public Methods Inherited and Not Overridden" name="PMi" value="0"/>
                        <Metric description="Raw Total Lines of Code" name="RTLOC" value="350"/>
                        <Metric description="Specialization Index" name="SIX" value="0.0"/>
                        <Metric description="Total Lines of Code" name="TLOC" value="281"/>
                        <Metric description="Weighted methods per Class" name="WMC" value="93"/>
                    </Metrics>
                    <Methods>
                        <Method constructor="false" lineEnd="291" lineStart="289" name="public ArrayList&lt;PartSnake&gt; getListPartSnake()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="147" lineStart="145" name="public Bitmap getBm()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="203" lineStart="201" name="public Bitmap getBodyBottomLeft()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="211" lineStart="209" name="public Bitmap getBodyBottomRight()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="195" lineStart="193" name="public Bitmap getBodyHorizontal()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="219" lineStart="217" name="public Bitmap getBodyTopLeft()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="227" lineStart="225" name="public Bitmap getBodyTopRight()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="187" lineStart="185" name="public Bitmap getBodyVertical()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="163" lineStart="161" name="public Bitmap getDown()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="171" lineStart="169" name="public Bitmap getLeft()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="179" lineStart="177" name="public Bitmap getRight()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="251" lineStart="249" name="public Bitmap getTailDown()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="235" lineStart="233" name="public Bitmap getTailLeft()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="259" lineStart="257" name="public Bitmap getTailRight()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="243" lineStart="241" name="public Bitmap getTailUp()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="155" lineStart="153" name="public Bitmap getUp()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="true" lineEnd="52" lineStart="25" name="public Snake Snake(Bitmap bm, int x, int y, int length)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="5.0"/>
                                <Metric description="Data Complexity" name="Di" value="5.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="5"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="61"/>
                                <Metric description="Nested Block Depth" name="NBD" value="2"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="59"/>
                                <Metric description="Number of Parameters" name="NOP" value="4"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="2"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="26"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="2"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="326" lineStart="324" name="public boolean isMoveD()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="299" lineStart="297" name="public boolean isMoveL()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="308" lineStart="306" name="public boolean isMoveR()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="317" lineStart="315" name="public boolean isMoveU()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="283" lineStart="281" name="public int getLength()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="267" lineStart="265" name="public int getX()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="275" lineStart="273" name="public int getY()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="356" lineStart="344" name="public void addPart()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="144.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="12"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="14"/>
                                <Metric description="Nested Block Depth" name="NBD" value="5"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="9"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="5"/>
                                <Metric description="Structural Complexity" name="Si" value="144"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="19"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="5"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="64" lineStart="60" name="public void drawSnake(Canvas canvas)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="9.25"/>
                                <Metric description="Data Complexity" name="Di" value="0.25"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="3"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="3"/>
                                <Metric description="Nested Block Depth" name="NBD" value="2"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="1"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="2"/>
                                <Metric description="Structural Complexity" name="Si" value="9"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="5"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="2"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="151" lineStart="149" name="public void setBm(Bitmap bm)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="207" lineStart="205" name="public void setBodyBottomLeft(Bitmap bodyBottomLeft)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="215" lineStart="213" name="public void setBodyBottomRight(Bitmap bodyBottomRight)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="199" lineStart="197" name="public void setBodyHorizontal(Bitmap bodyHorizontal)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="223" lineStart="221" name="public void setBodyTopLeft(Bitmap bodyTopLeft)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="231" lineStart="229" name="public void setBodyTopRight(Bitmap bodyTopRight)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="191" lineStart="189" name="public void setBodyVertical(Bitmap bodyVertical)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="167" lineStart="165" name="public void setDown(Bitmap down)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="175" lineStart="173" name="public void setLeft(Bitmap left)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="287" lineStart="285" name="public void setLength(int length)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="295" lineStart="293" name="public void setListPartSnake(ArrayList&lt;PartSnake&gt; listPartSnake)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="331" lineStart="328" name="public void setMoveD(boolean moveD)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.5"/>
                                <Metric description="Data Complexity" name="Di" value="0.5"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="1"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="1"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="4"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="304" lineStart="301" name="public void setMoveL(boolean moveL)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.5"/>
                                <Metric description="Data Complexity" name="Di" value="0.5"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="1"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="1"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="4"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="313" lineStart="310" name="public void setMoveR(boolean moveR)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.5"/>
                                <Metric description="Data Complexity" name="Di" value="0.5"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="1"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="1"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="4"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="322" lineStart="319" name="public void setMoveU(boolean moveU)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.5"/>
                                <Metric description="Data Complexity" name="Di" value="0.5"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="1"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="1"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="4"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="183" lineStart="181" name="public void setRight(Bitmap right)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="255" lineStart="253" name="public void setTailDown(Bitmap tailDown)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="239" lineStart="237" name="public void setTailLeft(Bitmap tailLeft)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="263" lineStart="261" name="public void setTailRight(Bitmap tailRight)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="247" lineStart="245" name="public void setTailUp(Bitmap tailUp)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="159" lineStart="157" name="public void setUp(Bitmap up)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="271" lineStart="269" name="public void setX(int x)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="279" lineStart="277" name="public void setY(int y)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="338" lineStart="333" name="public void stop()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="4"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="6"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="143" lineStart="70" name="public void update()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="4356.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="66"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="69"/>
                                <Metric description="Nested Block Depth" name="NBD" value="11"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="62"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="7"/>
                                <Metric description="Structural Complexity" name="Si" value="4356"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="77"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="37"/>
                            </Metrics>
                        </Method>
                    </Methods>
                </Class>
            </Classes>
        </Package>
        <Package name="space_invaders">
            <Metrics>
                <Metric description="Abstractness" name="A" value="0.0"/>
                <Metric description="Class Categorical Relational Cohesion" name="CCRC" value="0.0"/>
                <Metric description="Afferent Coupling" name="Ca" value="1"/>
                <Metric description="Efferent Coupling" name="Ce" value="1"/>
                <Metric description="Normalized Distance from Main Sequence" name="DMS" value="0.5"/>
                <Metric description="Instability" name="I" value="0.5"/>
                <Metric description="Number of Classes" name="NOC" value="6"/>
                <Metric description="Number of Interfaces and Abstract Classes" name="NOI" value="0"/>
                <Metric description="Package Relative System Complexity" name="PkgRCi" value="1.30952381"/>
                <Metric description="Package Total System Complexity" name="PkgTCi" value="55.0"/>
                <Metric description="Total Lines of Code" name="TLOC" value="509"/>
            </Metrics>
            <Classes>
                <Class name="Bullet" sourceFile="./app/src/main/java/space_invaders/Bullet.java">
                    <Metrics>
                        <Metric description="Attribute Hiding Factor" name="AHF" value="0.307692308"/>
                        <Metric description="Attribute Inheritance Factor" name="AIF" value="0.0"/>
                        <Metric description="Number of Attributes (All)" name="Aa" value="13"/>
                        <Metric description="Number of Attributes Defined" name="Ad" value="13"/>
                        <Metric description="Number of Attributes Inherited and Not Overridden" name="Ai" value="0"/>
                        <Metric description="Number of Attributes Inherited (Total)" name="Ait" value="0"/>
                        <Metric description="Number of Attributes Overridden" name="Ao" value="0"/>
                        <Metric description="Number of Public Attributes Defined" name="Av" value="4"/>
                        <Metric description="Class Relative System Complexity" name="ClRCi" value="1.4"/>
                        <Metric description="Class Total System Complexity" name="ClTCi" value="14.0"/>
                        <Metric description="Depth of Inheritance Tree" name="DIT" value="1"/>
                        <Metric description="Number of Hidden Methods Defined" name="HMd" value="0"/>
                        <Metric description="Number of Hidden Methods Inherited and Not Overridden" name="HMi" value="0"/>
                        <Metric description="Lack of Cohesion Methods (H-S)" name="LCOM*" value="0.871794872"/>
                        <Metric description="Method Hiding Factor" name="MHF" value="1.0"/>
                        <Metric description="Method Inheritance Factor" name="MIF" value="0.0"/>
                        <Metric description="Number of Methods (All)" name="Ma" value="10"/>
                        <Metric description="Number of Methods Defined" name="Md" value="10"/>
                        <Metric description="Number of Methods Inherited and Not Overridden" name="Mi" value="0"/>
                        <Metric description="Number of Methods Inherited (Total)" name="Mit" value="0"/>
                        <Metric description="Number of Methods Overridden" name="Mo" value="0"/>
                        <Metric description="Number of Attributes" name="NF" value="13"/>
                        <Metric description="Number of Methods" name="NM" value="9"/>
                        <Metric description="Number of Methods Added to Inheritance" name="NMA" value="10"/>
                        <Metric description="Number of Inherited Methods" name="NMI" value="0"/>
                        <Metric description="Number of Ancestors" name="NOA" value="0"/>
                        <Metric description="Number of Children" name="NOCh" value="0"/>
                        <Metric description="Number of Descendants" name="NOD" value="0"/>
                        <Metric description="Number of Links" name="NOL" value="0"/>
                        <Metric description="Number of Parents" name="NOPa" value="0"/>
                        <Metric description="Number of Overridden Methods" name="NORM" value="0"/>
                        <Metric description="Number of Public Attributes" name="NPF" value="2"/>
                        <Metric description="Number of Public Methods" name="NPM" value="9"/>
                        <Metric description="Number of Static Attributes" name="NSF" value="0"/>
                        <Metric description="Number of Static Methods" name="NSM" value="0"/>
                        <Metric description="Public Methods Ratio" name="PMR" value="1.0"/>
                        <Metric description="Number of Public Methods Defined" name="PMd" value="10"/>
                        <Metric description="Number of Public Methods Inherited and Not Overridden" name="PMi" value="0"/>
                        <Metric description="Raw Total Lines of Code" name="RTLOC" value="118"/>
                        <Metric description="Specialization Index" name="SIX" value="0.0"/>
                        <Metric description="Total Lines of Code" name="TLOC" value="69"/>
                        <Metric description="Weighted methods per Class" name="WMC" value="13"/>
                    </Metrics>
                    <Methods>
                        <Method constructor="false" lineEnd="61" lineStart="59" name="public Bitmap getBitmap()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="true" lineEnd="53" lineStart="38" name="public Bullet Bullet(Context context, int screenY)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="3.0"/>
                                <Metric description="Data Complexity" name="Di" value="3.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="3"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="2"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="2"/>
                                <Metric description="Number of Parameters" name="NOP" value="2"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="8"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="57" lineStart="55" name="public RectF getRect()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="73" lineStart="71" name="public boolean getStatus()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="107" lineStart="98" name="public boolean shoot(float startX, float startY, int direction)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="4.0"/>
                                <Metric description="Data Complexity" name="Di" value="4.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="4"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="1"/>
                                <Metric description="Nested Block Depth" name="NBD" value="2"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="3"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="1"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="10"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="2"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="69" lineStart="67" name="public float getHeight()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="89" lineStart="83" name="public float getRange()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="4"/>
                                <Metric description="Nested Block Depth" name="NBD" value="2"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="2"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="2"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="7"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="2"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="65" lineStart="63" name="public float getWidth()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="77" lineStart="75" name="public void setInactive()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="126" lineStart="114" name="public void update(long fps)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="9"/>
                                <Metric description="Nested Block Depth" name="NBD" value="2"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="7"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="2"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="11"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="2"/>
                            </Metrics>
                        </Method>
                    </Methods>
                </Class>
                <Class name="Constants" sourceFile="./app/src/main/java/space_invaders/Constants.java">
                    <Metrics>
                        <Metric description="Attribute Hiding Factor" name="AHF" value="1.0"/>
                        <Metric description="Attribute Inheritance Factor" name="AIF" value="0.0"/>
                        <Metric description="Number of Attributes (All)" name="Aa" value="2"/>
                        <Metric description="Number of Attributes Defined" name="Ad" value="2"/>
                        <Metric description="Number of Attributes Inherited and Not Overridden" name="Ai" value="0"/>
                        <Metric description="Number of Attributes Inherited (Total)" name="Ait" value="0"/>
                        <Metric description="Number of Attributes Overridden" name="Ao" value="0"/>
                        <Metric description="Number of Public Attributes Defined" name="Av" value="2"/>
                        <Metric description="Depth of Inheritance Tree" name="DIT" value="1"/>
                        <Metric description="Number of Hidden Methods Defined" name="HMd" value="0"/>
                        <Metric description="Number of Hidden Methods Inherited and Not Overridden" name="HMi" value="0"/>
                        <Metric description="Lack of Cohesion Methods (H-S)" name="LCOM*" value="0.0"/>
                        <Metric description="Number of Methods (All)" name="Ma" value="0"/>
                        <Metric description="Number of Methods Defined" name="Md" value="0"/>
                        <Metric description="Number of Methods Inherited and Not Overridden" name="Mi" value="0"/>
                        <Metric description="Number of Methods Inherited (Total)" name="Mit" value="0"/>
                        <Metric description="Number of Methods Overridden" name="Mo" value="0"/>
                        <Metric description="Number of Attributes" name="NF" value="2"/>
                        <Metric description="Number of Methods" name="NM" value="0"/>
                        <Metric description="Number of Methods Added to Inheritance" name="NMA" value="0"/>
                        <Metric description="Number of Inherited Methods" name="NMI" value="0"/>
                        <Metric description="Number of Ancestors" name="NOA" value="0"/>
                        <Metric description="Number of Children" name="NOCh" value="0"/>
                        <Metric description="Number of Descendants" name="NOD" value="0"/>
                        <Metric description="Number of Links" name="NOL" value="0"/>
                        <Metric description="Number of Parents" name="NOPa" value="0"/>
                        <Metric description="Number of Overridden Methods" name="NORM" value="0"/>
                        <Metric description="Number of Public Attributes" name="NPF" value="2"/>
                        <Metric description="Number of Public Methods" name="NPM" value="0"/>
                        <Metric description="Number of Static Attributes" name="NSF" value="2"/>
                        <Metric description="Number of Static Methods" name="NSM" value="0"/>
                        <Metric description="Number of Public Methods Defined" name="PMd" value="0"/>
                        <Metric description="Number of Public Methods Inherited and Not Overridden" name="PMi" value="0"/>
                        <Metric description="Raw Total Lines of Code" name="RTLOC" value="4"/>
                        <Metric description="Total Lines of Code" name="TLOC" value="4"/>
                        <Metric description="Weighted methods per Class" name="WMC" value="0"/>
                    </Metrics>
                    <Methods/>
                </Class>
                <Class name="DefenceBrick" sourceFile="./app/src/main/java/space_invaders/DefenceBrick.java">
                    <Metrics>
                        <Metric description="Attribute Hiding Factor" name="AHF" value="0.0"/>
                        <Metric description="Attribute Inheritance Factor" name="AIF" value="0.0"/>
                        <Metric description="Number of Attributes (All)" name="Aa" value="2"/>
                        <Metric description="Number of Attributes Defined" name="Ad" value="2"/>
                        <Metric description="Number of Attributes Inherited and Not Overridden" name="Ai" value="0"/>
                        <Metric description="Number of Attributes Inherited (Total)" name="Ait" value="0"/>
                        <Metric description="Number of Attributes Overridden" name="Ao" value="0"/>
                        <Metric description="Number of Public Attributes Defined" name="Av" value="0"/>
                        <Metric description="Class Relative System Complexity" name="ClRCi" value="2.0"/>
                        <Metric description="Class Total System Complexity" name="ClTCi" value="8.0"/>
                        <Metric description="Depth of Inheritance Tree" name="DIT" value="1"/>
                        <Metric description="Number of Hidden Methods Defined" name="HMd" value="0"/>
                        <Metric description="Number of Hidden Methods Inherited and Not Overridden" name="HMi" value="0"/>
                        <Metric description="Lack of Cohesion Methods (H-S)" name="LCOM*" value="0.5"/>
                        <Metric description="Method Hiding Factor" name="MHF" value="1.0"/>
                        <Metric description="Method Inheritance Factor" name="MIF" value="0.0"/>
                        <Metric description="Number of Methods (All)" name="Ma" value="4"/>
                        <Metric description="Number of Methods Defined" name="Md" value="4"/>
                        <Metric description="Number of Methods Inherited and Not Overridden" name="Mi" value="0"/>
                        <Metric description="Number of Methods Inherited (Total)" name="Mit" value="0"/>
                        <Metric description="Number of Methods Overridden" name="Mo" value="0"/>
                        <Metric description="Number of Attributes" name="NF" value="2"/>
                        <Metric description="Number of Methods" name="NM" value="3"/>
                        <Metric description="Number of Methods Added to Inheritance" name="NMA" value="4"/>
                        <Metric description="Number of Inherited Methods" name="NMI" value="0"/>
                        <Metric description="Number of Ancestors" name="NOA" value="0"/>
                        <Metric description="Number of Children" name="NOCh" value="0"/>
                        <Metric description="Number of Descendants" name="NOD" value="0"/>
                        <Metric description="Number of Links" name="NOL" value="0"/>
                        <Metric description="Number of Parents" name="NOPa" value="0"/>
                        <Metric description="Number of Overridden Methods" name="NORM" value="0"/>
                        <Metric description="Number of Public Attributes" name="NPF" value="0"/>
                        <Metric description="Number of Public Methods" name="NPM" value="3"/>
                        <Metric description="Number of Static Attributes" name="NSF" value="0"/>
                        <Metric description="Number of Static Methods" name="NSM" value="0"/>
                        <Metric description="Public Methods Ratio" name="PMR" value="1.0"/>
                        <Metric description="Number of Public Methods Defined" name="PMd" value="4"/>
                        <Metric description="Number of Public Methods Inherited and Not Overridden" name="PMi" value="0"/>
                        <Metric description="Raw Total Lines of Code" name="RTLOC" value="40"/>
                        <Metric description="Specialization Index" name="SIX" value="0.0"/>
                        <Metric description="Total Lines of Code" name="TLOC" value="22"/>
                        <Metric description="Weighted methods per Class" name="WMC" value="4"/>
                    </Metrics>
                    <Methods>
                        <Method constructor="true" lineEnd="31" lineStart="11" name="public DefenceBrick DefenceBrick(int row, int column, int shelterNumber, int screenX, int screenY)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="6.0"/>
                                <Metric description="Data Complexity" name="Di" value="6.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="6"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="27"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="27"/>
                                <Metric description="Number of Parameters" name="NOP" value="5"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="9"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="35" lineStart="33" name="public RectF getRect()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="43" lineStart="41" name="public boolean getVisibility()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="39" lineStart="37" name="public void setInvisible()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                    </Methods>
                </Class>
                <Class name="Invader" sourceFile="./app/src/main/java/space_invaders/Invader.java">
                    <Metrics>
                        <Metric description="Attribute Hiding Factor" name="AHF" value="0.416666667"/>
                        <Metric description="Attribute Inheritance Factor" name="AIF" value="0.0"/>
                        <Metric description="Number of Attributes (All)" name="Aa" value="12"/>
                        <Metric description="Number of Attributes Defined" name="Ad" value="12"/>
                        <Metric description="Number of Attributes Inherited and Not Overridden" name="Ai" value="0"/>
                        <Metric description="Number of Attributes Inherited (Total)" name="Ait" value="0"/>
                        <Metric description="Number of Attributes Overridden" name="Ao" value="0"/>
                        <Metric description="Number of Public Attributes Defined" name="Av" value="5"/>
                        <Metric description="Class Relative System Complexity" name="ClRCi" value="1.454545455"/>
                        <Metric description="Class Total System Complexity" name="ClTCi" value="16.0"/>
                        <Metric description="Depth of Inheritance Tree" name="DIT" value="1"/>
                        <Metric description="Number of Hidden Methods Defined" name="HMd" value="0"/>
                        <Metric description="Number of Hidden Methods Inherited and Not Overridden" name="HMi" value="0"/>
                        <Metric description="Lack of Cohesion Methods (H-S)" name="LCOM*" value="0.825"/>
                        <Metric description="Method Hiding Factor" name="MHF" value="1.0"/>
                        <Metric description="Method Inheritance Factor" name="MIF" value="0.0"/>
                        <Metric description="Number of Methods (All)" name="Ma" value="11"/>
                        <Metric description="Number of Methods Defined" name="Md" value="11"/>
                        <Metric description="Number of Methods Inherited and Not Overridden" name="Mi" value="0"/>
                        <Metric description="Number of Methods Inherited (Total)" name="Mit" value="0"/>
                        <Metric description="Number of Methods Overridden" name="Mo" value="0"/>
                        <Metric description="Number of Attributes" name="NF" value="12"/>
                        <Metric description="Number of Methods" name="NM" value="10"/>
                        <Metric description="Number of Methods Added to Inheritance" name="NMA" value="11"/>
                        <Metric description="Number of Inherited Methods" name="NMI" value="0"/>
                        <Metric description="Number of Ancestors" name="NOA" value="0"/>
                        <Metric description="Number of Children" name="NOCh" value="0"/>
                        <Metric description="Number of Descendants" name="NOD" value="0"/>
                        <Metric description="Number of Links" name="NOL" value="0"/>
                        <Metric description="Number of Parents" name="NOPa" value="0"/>
                        <Metric description="Number of Overridden Methods" name="NORM" value="0"/>
                        <Metric description="Number of Public Attributes" name="NPF" value="2"/>
                        <Metric description="Number of Public Methods" name="NPM" value="10"/>
                        <Metric description="Number of Static Attributes" name="NSF" value="0"/>
                        <Metric description="Number of Static Methods" name="NSM" value="0"/>
                        <Metric description="Public Methods Ratio" name="PMR" value="1.0"/>
                        <Metric description="Number of Public Methods Defined" name="PMd" value="11"/>
                        <Metric description="Number of Public Methods Inherited and Not Overridden" name="PMi" value="0"/>
                        <Metric description="Raw Total Lines of Code" name="RTLOC" value="142"/>
                        <Metric description="Specialization Index" name="SIX" value="0.0"/>
                        <Metric description="Total Lines of Code" name="TLOC" value="82"/>
                        <Metric description="Weighted methods per Class" name="WMC" value="20"/>
                    </Metrics>
                    <Methods>
                        <Method constructor="false" lineEnd="76" lineStart="74" name="public Bitmap getBitmap()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="true" lineEnd="60" lineStart="38" name="public Invader Invader(Context context, int row, int column, int screenX, int screenY)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="6.0"/>
                                <Metric description="Data Complexity" name="Di" value="6.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="6"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="8"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="8"/>
                                <Metric description="Number of Parameters" name="NOP" value="5"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="12"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="72" lineStart="70" name="public RectF getRect()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="68" lineStart="66" name="public boolean getVisibility()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="151" lineStart="133" name="public boolean shootTheTarget(float spaceShipX, float spaceShipLength)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="3.0"/>
                                <Metric description="Data Complexity" name="Di" value="3.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="3"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="18"/>
                                <Metric description="Nested Block Depth" name="NBD" value="3"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="13"/>
                                <Metric description="Number of Parameters" name="NOP" value="2"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="5"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="14"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="7"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="88" lineStart="86" name="public float getLength()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="80" lineStart="78" name="public float getX()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="84" lineStart="82" name="public float getY()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="124" lineStart="114" name="public void Swap()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="5"/>
                                <Metric description="Nested Block Depth" name="NBD" value="2"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="3"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="2"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="9"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="2"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="64" lineStart="62" name="public void setInvisible()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="108" lineStart="95" name="public void update(long fps)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="11"/>
                                <Metric description="Nested Block Depth" name="NBD" value="2"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="8"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="3"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="12"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="3"/>
                            </Metrics>
                        </Method>
                    </Methods>
                </Class>
                <Class name="SpaceInvadersView" sourceFile="./app/src/main/java/space_invaders/SpaceInvadersView.java">
                    <Metrics>
                        <Metric description="Attribute Hiding Factor" name="AHF" value="0.25"/>
                        <Metric description="Attribute Inheritance Factor" name="AIF" value="0.0"/>
                        <Metric description="Number of Attributes (All)" name="Aa" value="24"/>
                        <Metric description="Number of Attributes Defined" name="Ad" value="24"/>
                        <Metric description="Number of Attributes Inherited and Not Overridden" name="Ai" value="0"/>
                        <Metric description="Number of Attributes Inherited (Total)" name="Ait" value="0"/>
                        <Metric description="Number of Attributes Overridden" name="Ao" value="0"/>
                        <Metric description="Number of Public Attributes Defined" name="Av" value="6"/>
                        <Metric description="Class Relative System Complexity" name="ClRCi" value="0.666666667"/>
                        <Metric description="Class Total System Complexity" name="ClTCi" value="6.0"/>
                        <Metric description="Depth of Inheritance Tree" name="DIT" value="1"/>
                        <Metric description="Number of Hidden Methods Defined" name="HMd" value="3"/>
                        <Metric description="Number of Hidden Methods Inherited and Not Overridden" name="HMi" value="0"/>
                        <Metric description="Lack of Cohesion Methods (H-S)" name="LCOM*" value="0.807291667"/>
                        <Metric description="Method Hiding Factor" name="MHF" value="0.666666667"/>
                        <Metric description="Method Inheritance Factor" name="MIF" value="0.0"/>
                        <Metric description="Number of Methods (All)" name="Ma" value="9"/>
                        <Metric description="Number of Methods Defined" name="Md" value="9"/>
                        <Metric description="Number of Methods Inherited and Not Overridden" name="Mi" value="0"/>
                        <Metric description="Number of Methods Inherited (Total)" name="Mit" value="0"/>
                        <Metric description="Number of Methods Overridden" name="Mo" value="0"/>
                        <Metric description="Number of Attributes" name="NF" value="24"/>
                        <Metric description="Number of Methods" name="NM" value="8"/>
                        <Metric description="Number of Methods Added to Inheritance" name="NMA" value="9"/>
                        <Metric description="Number of Inherited Methods" name="NMI" value="0"/>
                        <Metric description="Number of Ancestors" name="NOA" value="0"/>
                        <Metric description="Number of Children" name="NOCh" value="0"/>
                        <Metric description="Number of Descendants" name="NOD" value="0"/>
                        <Metric description="Number of Links" name="NOL" value="0"/>
                        <Metric description="Number of Parents" name="NOPa" value="0"/>
                        <Metric description="Number of Overridden Methods" name="NORM" value="0"/>
                        <Metric description="Number of Public Attributes" name="NPF" value="2"/>
                        <Metric description="Number of Public Methods" name="NPM" value="5"/>
                        <Metric description="Number of Static Attributes" name="NSF" value="0"/>
                        <Metric description="Number of Static Methods" name="NSM" value="0"/>
                        <Metric description="Public Methods Ratio" name="PMR" value="0.666666667"/>
                        <Metric description="Number of Public Methods Defined" name="PMd" value="6"/>
                        <Metric description="Number of Public Methods Inherited and Not Overridden" name="PMi" value="0"/>
                        <Metric description="Raw Total Lines of Code" name="RTLOC" value="438"/>
                        <Metric description="Specialization Index" name="SIX" value="0.0"/>
                        <Metric description="Total Lines of Code" name="TLOC" value="273"/>
                        <Metric description="Weighted methods per Class" name="WMC" value="75"/>
                    </Metrics>
                    <Methods>
                        <Method constructor="false" lineEnd="382" lineStart="315" name="private void draw()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="25"/>
                                <Metric description="Nested Block Depth" name="NBD" value="4"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="17"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="8"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="45"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="9"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="128" lineStart="102" name="private void play()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="11"/>
                                <Metric description="Nested Block Depth" name="NBD" value="4"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="6"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="5"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="23"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="7"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="309" lineStart="157" name="private void update()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="43"/>
                                <Metric description="Nested Block Depth" name="NBD" value="7"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="25"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="18"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="111"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="42"/>
                            </Metrics>
                        </Method>
                        <Method constructor="true" lineEnd="96" lineStart="83" name="public SpaceInvadersView SpaceInvadersView(Context context, int x, int y)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="4.0"/>
                                <Metric description="Data Complexity" name="Di" value="4.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="4"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="3"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="9"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="434" lineStart="389" name="public boolean onTouchEvent(MotionEvent motionEvent)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="2.0"/>
                                <Metric description="Data Complexity" name="Di" value="2.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="2"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="26"/>
                                <Metric description="Nested Block Depth" name="NBD" value="6"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="19"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="7"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="28"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="9"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="463" lineStart="459" name="public void gameOver()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="5"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="448" lineStart="441" name="public void pause()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="2"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="8"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="457" lineStart="453" name="public void resume()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="5"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="151" lineStart="134" name="public void run()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="6"/>
                                <Metric description="Nested Block Depth" name="NBD" value="3"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="3"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="3"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="13"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="4"/>
                            </Metrics>
                        </Method>
                    </Methods>
                </Class>
                <Class name="SpaceShip" sourceFile="./app/src/main/java/space_invaders/SpaceShip.java">
                    <Metrics>
                        <Metric description="Attribute Hiding Factor" name="AHF" value="0.363636364"/>
                        <Metric description="Attribute Inheritance Factor" name="AIF" value="0.0"/>
                        <Metric description="Number of Attributes (All)" name="Aa" value="11"/>
                        <Metric description="Number of Attributes Defined" name="Ad" value="11"/>
                        <Metric description="Number of Attributes Inherited and Not Overridden" name="Ai" value="0"/>
                        <Metric description="Number of Attributes Inherited (Total)" name="Ait" value="0"/>
                        <Metric description="Number of Attributes Overridden" name="Ao" value="0"/>
                        <Metric description="Number of Public Attributes Defined" name="Av" value="4"/>
                        <Metric description="Class Relative System Complexity" name="ClRCi" value="1.375"/>
                        <Metric description="Class Total System Complexity" name="ClTCi" value="11.0"/>
                        <Metric description="Depth of Inheritance Tree" name="DIT" value="1"/>
                        <Metric description="Number of Hidden Methods Defined" name="HMd" value="0"/>
                        <Metric description="Number of Hidden Methods Inherited and Not Overridden" name="HMi" value="0"/>
                        <Metric description="Lack of Cohesion Methods (H-S)" name="LCOM*" value="0.857142857"/>
                        <Metric description="Method Hiding Factor" name="MHF" value="1.0"/>
                        <Metric description="Method Inheritance Factor" name="MIF" value="0.0"/>
                        <Metric description="Number of Methods (All)" name="Ma" value="8"/>
                        <Metric description="Number of Methods Defined" name="Md" value="8"/>
                        <Metric description="Number of Methods Inherited and Not Overridden" name="Mi" value="0"/>
                        <Metric description="Number of Methods Inherited (Total)" name="Mit" value="0"/>
                        <Metric description="Number of Methods Overridden" name="Mo" value="0"/>
                        <Metric description="Number of Attributes" name="NF" value="11"/>
                        <Metric description="Number of Methods" name="NM" value="7"/>
                        <Metric description="Number of Methods Added to Inheritance" name="NMA" value="8"/>
                        <Metric description="Number of Inherited Methods" name="NMI" value="0"/>
                        <Metric description="Number of Ancestors" name="NOA" value="0"/>
                        <Metric description="Number of Children" name="NOCh" value="0"/>
                        <Metric description="Number of Descendants" name="NOD" value="0"/>
                        <Metric description="Number of Links" name="NOL" value="0"/>
                        <Metric description="Number of Parents" name="NOPa" value="0"/>
                        <Metric description="Number of Overridden Methods" name="NORM" value="0"/>
                        <Metric description="Number of Public Attributes" name="NPF" value="3"/>
                        <Metric description="Number of Public Methods" name="NPM" value="7"/>
                        <Metric description="Number of Static Attributes" name="NSF" value="0"/>
                        <Metric description="Number of Static Methods" name="NSM" value="0"/>
                        <Metric description="Public Methods Ratio" name="PMR" value="1.0"/>
                        <Metric description="Number of Public Methods Defined" name="PMd" value="8"/>
                        <Metric description="Number of Public Methods Inherited and Not Overridden" name="PMi" value="0"/>
                        <Metric description="Raw Total Lines of Code" name="RTLOC" value="98"/>
                        <Metric description="Specialization Index" name="SIX" value="0.0"/>
                        <Metric description="Total Lines of Code" name="TLOC" value="59"/>
                        <Metric description="Weighted methods per Class" name="WMC" value="12"/>
                    </Metrics>
                    <Methods>
                        <Method constructor="false" lineEnd="62" lineStart="60" name="public Bitmap getBitmap()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="58" lineStart="56" name="public RectF getRect()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="true" lineEnd="54" lineStart="33" name="public SpaceShip SpaceShip(Context context, int screenX, int screenY)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="4.0"/>
                                <Metric description="Data Complexity" name="Di" value="4.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="4"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="4"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="4"/>
                                <Metric description="Number of Parameters" name="NOP" value="3"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="10"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="70" lineStart="68" name="public float getHeight()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="74" lineStart="72" name="public float getLength()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="66" lineStart="64" name="public float getX()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="78" lineStart="76" name="public void setMovementState(int state)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="105" lineStart="86" name="public void update(long fps)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="18"/>
                                <Metric description="Nested Block Depth" name="NBD" value="3"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="12"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="6"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="18"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="5"/>
                            </Metrics>
                        </Method>
                    </Methods>
                </Class>
            </Classes>
        </Package>
        <Package name="tetris">
            <Metrics>
                <Metric description="Abstractness" name="A" value="0.2"/>
                <Metric description="Class Categorical Relational Cohesion" name="CCRC" value="20.0"/>
                <Metric description="Afferent Coupling" name="Ca" value="1"/>
                <Metric description="Efferent Coupling" name="Ce" value="1"/>
                <Metric description="Normalized Distance from Main Sequence" name="DMS" value="0.3"/>
                <Metric description="Instability" name="I" value="0.5"/>
                <Metric description="Number of Classes" name="NOC" value="5"/>
                <Metric description="Number of Interfaces and Abstract Classes" name="NOI" value="1"/>
                <Metric description="Package Relative System Complexity" name="PkgRCi" value="1.133333333"/>
                <Metric description="Package Total System Complexity" name="PkgTCi" value="51.0"/>
                <Metric description="Total Lines of Code" name="TLOC" value="2215"/>
            </Metrics>
            <Classes>
                <Class name="Maps" sourceFile="./app/src/main/java/tetris/Maps.java">
                    <Metrics>
                        <Metric description="Attribute Hiding Factor" name="AHF" value="1.0"/>
                        <Metric description="Attribute Inheritance Factor" name="AIF" value="0.0"/>
                        <Metric description="Number of Attributes (All)" name="Aa" value="2"/>
                        <Metric description="Number of Attributes Defined" name="Ad" value="2"/>
                        <Metric description="Number of Attributes Inherited and Not Overridden" name="Ai" value="0"/>
                        <Metric description="Number of Attributes Inherited (Total)" name="Ait" value="0"/>
                        <Metric description="Number of Attributes Overridden" name="Ao" value="0"/>
                        <Metric description="Number of Public Attributes Defined" name="Av" value="2"/>
                        <Metric description="Class Relative System Complexity" name="ClRCi" value="1.0"/>
                        <Metric description="Class Total System Complexity" name="ClTCi" value="2.0"/>
                        <Metric description="Depth of Inheritance Tree" name="DIT" value="1"/>
                        <Metric description="Number of Hidden Methods Defined" name="HMd" value="1"/>
                        <Metric description="Number of Hidden Methods Inherited and Not Overridden" name="HMi" value="0"/>
                        <Metric description="Lack of Cohesion Methods (H-S)" name="LCOM*" value="1.5"/>
                        <Metric description="Method Hiding Factor" name="MHF" value="0.5"/>
                        <Metric description="Method Inheritance Factor" name="MIF" value="0.0"/>
                        <Metric description="Number of Methods (All)" name="Ma" value="2"/>
                        <Metric description="Number of Methods Defined" name="Md" value="2"/>
                        <Metric description="Number of Methods Inherited and Not Overridden" name="Mi" value="0"/>
                        <Metric description="Number of Methods Inherited (Total)" name="Mit" value="0"/>
                        <Metric description="Number of Methods Overridden" name="Mo" value="0"/>
                        <Metric description="Number of Attributes" name="NF" value="2"/>
                        <Metric description="Number of Methods" name="NM" value="2"/>
                        <Metric description="Number of Methods Added to Inheritance" name="NMA" value="2"/>
                        <Metric description="Number of Inherited Methods" name="NMI" value="0"/>
                        <Metric description="Number of Ancestors" name="NOA" value="0"/>
                        <Metric description="Number of Children" name="NOCh" value="0"/>
                        <Metric description="Number of Descendants" name="NOD" value="0"/>
                        <Metric description="Number of Links" name="NOL" value="0"/>
                        <Metric description="Number of Parents" name="NOPa" value="0"/>
                        <Metric description="Number of Overridden Methods" name="NORM" value="0"/>
                        <Metric description="Number of Public Attributes" name="NPF" value="0"/>
                        <Metric description="Number of Public Methods" name="NPM" value="1"/>
                        <Metric description="Number of Static Attributes" name="NSF" value="0"/>
                        <Metric description="Number of Static Methods" name="NSM" value="0"/>
                        <Metric description="Public Methods Ratio" name="PMR" value="0.5"/>
                        <Metric description="Number of Public Methods Defined" name="PMd" value="1"/>
                        <Metric description="Number of Public Methods Inherited and Not Overridden" name="PMi" value="0"/>
                        <Metric description="Raw Total Lines of Code" name="RTLOC" value="15"/>
                        <Metric description="Specialization Index" name="SIX" value="0.0"/>
                        <Metric description="Total Lines of Code" name="TLOC" value="11"/>
                        <Metric description="Weighted methods per Class" name="WMC" value="2"/>
                    </Metrics>
                    <Methods>
                        <Method constructor="false" lineEnd="19" lineStart="15" name="protected void onCreate(Bundle savedInstanceState)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="4"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="23" lineStart="21" name="public void onExit(View v)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                    </Methods>
                </Class>
                <Class name="Rotation" sourceFile="./app/src/main/java/tetris/Rotation.java">
                    <Metrics>
                        <Metric description="Attribute Hiding Factor" name="AHF" value="1.0"/>
                        <Metric description="Attribute Inheritance Factor" name="AIF" value="0.0"/>
                        <Metric description="Number of Attributes (All)" name="Aa" value="16"/>
                        <Metric description="Number of Attributes Defined" name="Ad" value="16"/>
                        <Metric description="Number of Attributes Inherited and Not Overridden" name="Ai" value="0"/>
                        <Metric description="Number of Attributes Inherited (Total)" name="Ait" value="0"/>
                        <Metric description="Number of Attributes Overridden" name="Ao" value="0"/>
                        <Metric description="Number of Public Attributes Defined" name="Av" value="16"/>
                        <Metric description="Class Relative System Complexity" name="ClRCi" value="0.75"/>
                        <Metric description="Class Total System Complexity" name="ClTCi" value="3.0"/>
                        <Metric description="Depth of Inheritance Tree" name="DIT" value="1"/>
                        <Metric description="Number of Hidden Methods Defined" name="HMd" value="0"/>
                        <Metric description="Number of Hidden Methods Inherited and Not Overridden" name="HMi" value="0"/>
                        <Metric description="Lack of Cohesion Methods (H-S)" name="LCOM*" value="0.958333333"/>
                        <Metric description="Method Hiding Factor" name="MHF" value="1.0"/>
                        <Metric description="Method Inheritance Factor" name="MIF" value="0.0"/>
                        <Metric description="Number of Methods (All)" name="Ma" value="4"/>
                        <Metric description="Number of Methods Defined" name="Md" value="4"/>
                        <Metric description="Number of Methods Inherited and Not Overridden" name="Mi" value="0"/>
                        <Metric description="Number of Methods Inherited (Total)" name="Mit" value="0"/>
                        <Metric description="Number of Methods Overridden" name="Mo" value="0"/>
                        <Metric description="Number of Attributes" name="NF" value="16"/>
                        <Metric description="Number of Methods" name="NM" value="3"/>
                        <Metric description="Number of Methods Added to Inheritance" name="NMA" value="4"/>
                        <Metric description="Number of Inherited Methods" name="NMI" value="0"/>
                        <Metric description="Number of Ancestors" name="NOA" value="0"/>
                        <Metric description="Number of Children" name="NOCh" value="0"/>
                        <Metric description="Number of Descendants" name="NOD" value="0"/>
                        <Metric description="Number of Links" name="NOL" value="1"/>
                        <Metric description="Number of Parents" name="NOPa" value="0"/>
                        <Metric description="Number of Overridden Methods" name="NORM" value="0"/>
                        <Metric description="Number of Public Attributes" name="NPF" value="15"/>
                        <Metric description="Number of Public Methods" name="NPM" value="3"/>
                        <Metric description="Number of Static Attributes" name="NSF" value="13"/>
                        <Metric description="Number of Static Methods" name="NSM" value="0"/>
                        <Metric description="Public Methods Ratio" name="PMR" value="1.0"/>
                        <Metric description="Number of Public Methods Defined" name="PMd" value="4"/>
                        <Metric description="Number of Public Methods Inherited and Not Overridden" name="PMi" value="0"/>
                        <Metric description="Raw Total Lines of Code" name="RTLOC" value="303"/>
                        <Metric description="Specialization Index" name="SIX" value="0.0"/>
                        <Metric description="Total Lines of Code" name="TLOC" value="300"/>
                        <Metric description="Weighted methods per Class" name="WMC" value="52"/>
                    </Metrics>
                    <Methods>
                        <Method constructor="true" lineEnd="26" lineStart="23" name="public Rotation Rotation(TetrisGame parent)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="2.0"/>
                                <Metric description="Data Complexity" name="Di" value="2.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="2"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="4"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="30" lineStart="28" name="public void rotateLeft()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="300" lineStart="36" name="public void rotateMove(Boolean rotateRight)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="124"/>
                                <Metric description="Nested Block Depth" name="NBD" value="9"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="118"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="6"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="269"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="49"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="34" lineStart="32" name="public void rotateRight()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                    </Methods>
                </Class>
                <Class name="Rotation.eventListen" sourceFile="./app/src/main/java/tetris/Rotation.java">
                    <Metrics>
                        <Metric description="Number of Attributes (All)" name="Aa" value="0"/>
                        <Metric description="Number of Attributes Defined" name="Ad" value="0"/>
                        <Metric description="Number of Attributes Inherited and Not Overridden" name="Ai" value="0"/>
                        <Metric description="Number of Attributes Inherited (Total)" name="Ait" value="0"/>
                        <Metric description="Number of Attributes Overridden" name="Ao" value="0"/>
                        <Metric description="Number of Public Attributes Defined" name="Av" value="0"/>
                        <Metric description="Class Relative System Complexity" name="ClRCi" value="4.0"/>
                        <Metric description="Class Total System Complexity" name="ClTCi" value="4.0"/>
                        <Metric description="Depth of Inheritance Tree" name="DIT" value="1"/>
                        <Metric description="Number of Hidden Methods Defined" name="HMd" value="0"/>
                        <Metric description="Number of Hidden Methods Inherited and Not Overridden" name="HMi" value="0"/>
                        <Metric description="Number of Methods (All)" name="Ma" value="0"/>
                        <Metric description="Number of Methods Defined" name="Md" value="0"/>
                        <Metric description="Number of Methods Inherited and Not Overridden" name="Mi" value="0"/>
                        <Metric description="Number of Methods Inherited (Total)" name="Mit" value="0"/>
                        <Metric description="Number of Methods Overridden" name="Mo" value="0"/>
                        <Metric description="Number of Attributes" name="NF" value="0"/>
                        <Metric description="Number of Methods" name="NM" value="1"/>
                        <Metric description="Number of Methods Added to Inheritance" name="NMA" value="1"/>
                        <Metric description="Number of Inherited Methods" name="NMI" value="0"/>
                        <Metric description="Number of Ancestors" name="NOA" value="0"/>
                        <Metric description="Number of Children" name="NOCh" value="0"/>
                        <Metric description="Number of Descendants" name="NOD" value="0"/>
                        <Metric description="Number of Links" name="NOL" value="0"/>
                        <Metric description="Number of Parents" name="NOPa" value="0"/>
                        <Metric description="Number of Overridden Methods" name="NORM" value="0"/>
                        <Metric description="Number of Public Attributes" name="NPF" value="0"/>
                        <Metric description="Number of Public Methods" name="NPM" value="0"/>
                        <Metric description="Number of Static Attributes" name="NSF" value="0"/>
                        <Metric description="Number of Static Methods" name="NSM" value="0"/>
                        <Metric description="Number of Public Methods Defined" name="PMd" value="0"/>
                        <Metric description="Number of Public Methods Inherited and Not Overridden" name="PMi" value="0"/>
                        <Metric description="Raw Total Lines of Code" name="RTLOC" value="3"/>
                        <Metric description="Specialization Index" name="SIX" value="0.0"/>
                        <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                        <Metric description="Weighted methods per Class" name="WMC" value="1"/>
                    </Metrics>
                    <Methods>
                        <Method constructor="false" lineEnd="305" lineStart="305" name="void onGetRotation(Point pt1, Point pt2, Point pt3, Point pt4)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="4.0"/>
                                <Metric description="Data Complexity" name="Di" value="4.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="4"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="4"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="1"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                    </Methods>
                </Class>
                <Class name="TetrisGame" sourceFile="./app/src/main/java/tetris/TetrisGame.java">
                    <Metrics>
                        <Metric description="Attribute Hiding Factor" name="AHF" value="1.0"/>
                        <Metric description="Attribute Inheritance Factor" name="AIF" value="0.0"/>
                        <Metric description="Number of Attributes (All)" name="Aa" value="80"/>
                        <Metric description="Number of Attributes Defined" name="Ad" value="80"/>
                        <Metric description="Number of Attributes Inherited and Not Overridden" name="Ai" value="0"/>
                        <Metric description="Number of Attributes Inherited (Total)" name="Ait" value="0"/>
                        <Metric description="Number of Attributes Overridden" name="Ao" value="0"/>
                        <Metric description="Number of Public Attributes Defined" name="Av" value="80"/>
                        <Metric description="Class Relative System Complexity" name="ClRCi" value="1.090909091"/>
                        <Metric description="Class Total System Complexity" name="ClTCi" value="36.0"/>
                        <Metric description="Depth of Inheritance Tree" name="DIT" value="1"/>
                        <Metric description="Number of Hidden Methods Defined" name="HMd" value="7"/>
                        <Metric description="Number of Hidden Methods Inherited and Not Overridden" name="HMi" value="0"/>
                        <Metric description="Lack of Cohesion Methods (H-S)" name="LCOM*" value="0.9359375"/>
                        <Metric description="Method Hiding Factor" name="MHF" value="0.787878788"/>
                        <Metric description="Method Inheritance Factor" name="MIF" value="0.0"/>
                        <Metric description="Number of Methods (All)" name="Ma" value="33"/>
                        <Metric description="Number of Methods Defined" name="Md" value="33"/>
                        <Metric description="Number of Methods Inherited and Not Overridden" name="Mi" value="0"/>
                        <Metric description="Number of Methods Inherited (Total)" name="Mit" value="0"/>
                        <Metric description="Number of Methods Overridden" name="Mo" value="0"/>
                        <Metric description="Number of Attributes" name="NF" value="66"/>
                        <Metric description="Number of Methods" name="NM" value="32"/>
                        <Metric description="Number of Methods Added to Inheritance" name="NMA" value="33"/>
                        <Metric description="Number of Inherited Methods" name="NMI" value="0"/>
                        <Metric description="Number of Ancestors" name="NOA" value="0"/>
                        <Metric description="Number of Children" name="NOCh" value="0"/>
                        <Metric description="Number of Descendants" name="NOD" value="0"/>
                        <Metric description="Number of Links" name="NOL" value="0"/>
                        <Metric description="Number of Parents" name="NOPa" value="0"/>
                        <Metric description="Number of Overridden Methods" name="NORM" value="0"/>
                        <Metric description="Number of Public Attributes" name="NPF" value="27"/>
                        <Metric description="Number of Public Methods" name="NPM" value="25"/>
                        <Metric description="Number of Static Attributes" name="NSF" value="10"/>
                        <Metric description="Number of Static Methods" name="NSM" value="0"/>
                        <Metric description="Public Methods Ratio" name="PMR" value="0.787878788"/>
                        <Metric description="Number of Public Methods Defined" name="PMd" value="26"/>
                        <Metric description="Number of Public Methods Inherited and Not Overridden" name="PMi" value="0"/>
                        <Metric description="Raw Total Lines of Code" name="RTLOC" value="2196"/>
                        <Metric description="Specialization Index" name="SIX" value="0.0"/>
                        <Metric description="Total Lines of Code" name="TLOC" value="1856"/>
                        <Metric description="Weighted methods per Class" name="WMC" value="448"/>
                    </Metrics>
                    <Methods>
                        <Method constructor="false" lineEnd="1189" lineStart="1174" name="int touchDir(int x1, int y1, int x2, int y2)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="5.0"/>
                                <Metric description="Data Complexity" name="Di" value="5.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="5"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="13"/>
                                <Metric description="Nested Block Depth" name="NBD" value="3"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="7"/>
                                <Metric description="Number of Parameters" name="NOP" value="4"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="6"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="20"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="5"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="233" lineStart="116" name="protected void onCreate(Bundle savedInstanceState)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="14"/>
                                <Metric description="Nested Block Depth" name="NBD" value="4"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="9"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="5"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="52"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="11"/>
                            </Metrics>
                        </Method>
                        <Method constructor="true" lineEnd="259" lineStart="257" name="public TetrisGame MainView(Context context)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="2.0"/>
                                <Metric description="Data Complexity" name="Di" value="2.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="2"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="1172" lineStart="1097" name="public boolean onTouchEvent(MotionEvent e)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="2.0"/>
                                <Metric description="Data Complexity" name="Di" value="2.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="2"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="28"/>
                                <Metric description="Nested Block Depth" name="NBD" value="6"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="17"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="11"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="74"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="20"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="1919" lineStart="1917" name="public int getRandom(int a, int b)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="3.0"/>
                                <Metric description="Data Complexity" name="Di" value="3.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="3"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="2"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="2"/>
                                <Metric description="Number of Parameters" name="NOP" value="2"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="855" lineStart="556" name="public void SRS(Point a, Point b, Point c, Point d)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="4.0"/>
                                <Metric description="Data Complexity" name="Di" value="4.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="4"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="86"/>
                                <Metric description="Nested Block Depth" name="NBD" value="18"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="75"/>
                                <Metric description="Number of Parameters" name="NOP" value="4"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="11"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="388"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="93"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="520" lineStart="517" name="public void blockPlace(int x, int y, int color)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="3.0"/>
                                <Metric description="Data Complexity" name="Di" value="3.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="3"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="3"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="4"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="1915" lineStart="1557" name="public void checkLine()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="264"/>
                                <Metric description="Nested Block Depth" name="NBD" value="10"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="248"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="16"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="331"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="74"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="546" lineStart="541" name="public void copyPoints()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="6"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="1555" lineStart="1536" name="public void getCenter()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="20"/>
                                <Metric description="Nested Block Depth" name="NBD" value="2"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="18"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="2"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="18"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="3"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="539" lineStart="529" name="public void getRotation()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="5"/>
                                <Metric description="Nested Block Depth" name="NBD" value="4"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="2"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="3"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="11"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="4"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="1534" lineStart="1480" name="public void ghostPiece()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="19"/>
                                <Metric description="Nested Block Depth" name="NBD" value="8"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="13"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="6"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="28"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="18"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="1455" lineStart="1415" name="public void hardDrop()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="15"/>
                                <Metric description="Nested Block Depth" name="NBD" value="8"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="9"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="6"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="6"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="13"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="901" lineStart="857" name="public void holdPiece()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="18"/>
                                <Metric description="Nested Block Depth" name="NBD" value="9"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="12"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="6"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="57"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="14"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="1946" lineStart="1921" name="public void lockPiece()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="11"/>
                                <Metric description="Nested Block Depth" name="NBD" value="4"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="5"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="6"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="27"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="8"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="360" lineStart="333" name="public void lose()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="25"/>
                                <Metric description="Nested Block Depth" name="NBD" value="5"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="22"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="3"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="31"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="7"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="1304" lineStart="1191" name="public void moveHorizontal(int a)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="48"/>
                                <Metric description="Nested Block Depth" name="NBD" value="9"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="41"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="7"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="122"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="44"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="1362" lineStart="1306" name="public void moveHorizontalOnce(int a)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="26"/>
                                <Metric description="Nested Block Depth" name="NBD" value="7"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="20"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="6"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="60"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="21"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="1095" lineStart="1049" name="public void nextPieceShow()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="24"/>
                                <Metric description="Nested Block Depth" name="NBD" value="8"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="21"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="3"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="83"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="22"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="1381" lineStart="1364" name="public void onClick(View v)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="2"/>
                                <Metric description="Nested Block Depth" name="NBD" value="4"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="2"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="16"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="5"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="1413" lineStart="1383" name="public void onDropClick(View v)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="4"/>
                                <Metric description="Nested Block Depth" name="NBD" value="5"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="1"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="3"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="27"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="7"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="114" lineStart="108" name="public void onGetRotation(Point pt1, Point pt2, Point pt3, Point pt4)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="4.0"/>
                                <Metric description="Data Complexity" name="Di" value="4.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="4"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="4"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="7"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="515" lineStart="400" name="public void onPause(View v)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="10"/>
                                <Metric description="Nested Block Depth" name="NBD" value="5"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="7"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="3"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="14"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="8"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="1478" lineStart="1457" name="public void onRotateClick(View v)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="2"/>
                                <Metric description="Nested Block Depth" name="NBD" value="4"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="2"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="20"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="4"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="527" lineStart="522" name="public void place2x2(int x, int y, int color)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="3.0"/>
                                <Metric description="Data Complexity" name="Di" value="3.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="3"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="4"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="4"/>
                                <Metric description="Number of Parameters" name="NOP" value="3"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="6"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="398" lineStart="373" name="public void readPreferences()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="2"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="23"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="371" lineStart="362" name="public void savePreferences()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="8"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="553" lineStart="548" name="public void translatePoints(int x, int y)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="2.0"/>
                                <Metric description="Data Complexity" name="Di" value="2.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="2"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="8"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="8"/>
                                <Metric description="Number of Parameters" name="NOP" value="2"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="6"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="925" lineStart="903" name="void check7bag(int rand)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="15"/>
                                <Metric description="Nested Block Depth" name="NBD" value="5"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="9"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="6"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="27"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="9"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="1047" lineStart="927" name="void getPiece()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="101"/>
                                <Metric description="Nested Block Depth" name="NBD" value="8"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="93"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="8"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="135"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="15"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="331" lineStart="307" name="void showBoard()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="12"/>
                                <Metric description="Nested Block Depth" name="NBD" value="9"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="6"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="6"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="29"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="10"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="254" lineStart="235" name="void startGame()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="20"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="2231" lineStart="2174" name="void usePiece()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="0.0"/>
                                <Metric description="Data Complexity" name="Di" value="0.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="0"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="26"/>
                                <Metric description="Nested Block Depth" name="NBD" value="10"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="24"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="2"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="84"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="23"/>
                            </Metrics>
                        </Method>
                    </Methods>
                </Class>
                <Class name="TetrisGame.MainView" sourceFile="./app/src/main/java/tetris/TetrisGame.java">
                    <Metrics>
                        <Metric description="Number of Attributes (All)" name="Aa" value="0"/>
                        <Metric description="Number of Attributes Defined" name="Ad" value="0"/>
                        <Metric description="Number of Attributes Inherited and Not Overridden" name="Ai" value="0"/>
                        <Metric description="Number of Attributes Inherited (Total)" name="Ait" value="0"/>
                        <Metric description="Number of Attributes Overridden" name="Ao" value="0"/>
                        <Metric description="Number of Public Attributes Defined" name="Av" value="0"/>
                        <Metric description="Class Relative System Complexity" name="ClRCi" value="1.2"/>
                        <Metric description="Class Total System Complexity" name="ClTCi" value="6.0"/>
                        <Metric description="Depth of Inheritance Tree" name="DIT" value="1"/>
                        <Metric description="Number of Hidden Methods Defined" name="HMd" value="0"/>
                        <Metric description="Number of Hidden Methods Inherited and Not Overridden" name="HMi" value="0"/>
                        <Metric description="Method Hiding Factor" name="MHF" value="1.0"/>
                        <Metric description="Method Inheritance Factor" name="MIF" value="0.0"/>
                        <Metric description="Number of Methods (All)" name="Ma" value="5"/>
                        <Metric description="Number of Methods Defined" name="Md" value="5"/>
                        <Metric description="Number of Methods Inherited and Not Overridden" name="Mi" value="0"/>
                        <Metric description="Number of Methods Inherited (Total)" name="Mit" value="0"/>
                        <Metric description="Number of Methods Overridden" name="Mo" value="0"/>
                        <Metric description="Number of Attributes" name="NF" value="0"/>
                        <Metric description="Number of Methods" name="NM" value="4"/>
                        <Metric description="Number of Methods Added to Inheritance" name="NMA" value="5"/>
                        <Metric description="Number of Inherited Methods" name="NMI" value="0"/>
                        <Metric description="Number of Ancestors" name="NOA" value="0"/>
                        <Metric description="Number of Children" name="NOCh" value="0"/>
                        <Metric description="Number of Descendants" name="NOD" value="0"/>
                        <Metric description="Number of Links" name="NOL" value="0"/>
                        <Metric description="Number of Parents" name="NOPa" value="0"/>
                        <Metric description="Number of Overridden Methods" name="NORM" value="0"/>
                        <Metric description="Number of Public Attributes" name="NPF" value="0"/>
                        <Metric description="Number of Public Methods" name="NPM" value="4"/>
                        <Metric description="Number of Static Attributes" name="NSF" value="0"/>
                        <Metric description="Number of Static Methods" name="NSM" value="0"/>
                        <Metric description="Public Methods Ratio" name="PMR" value="1.0"/>
                        <Metric description="Number of Public Methods Defined" name="PMd" value="5"/>
                        <Metric description="Number of Public Methods Inherited and Not Overridden" name="PMi" value="0"/>
                        <Metric description="Raw Total Lines of Code" name="RTLOC" value="50"/>
                        <Metric description="Specialization Index" name="SIX" value="0.0"/>
                        <Metric description="Total Lines of Code" name="TLOC" value="45"/>
                        <Metric description="Weighted methods per Class" name="WMC" value="9"/>
                    </Metrics>
                    <Methods>
                        <Method constructor="true" lineEnd="259" lineStart="257" name="public MainView MainView(Context context)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="2.0"/>
                                <Metric description="Data Complexity" name="Di" value="2.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="2"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="3"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="285" lineStart="277" name="public Rect getScreenRect()">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="6"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="6"/>
                                <Metric description="Number of Parameters" name="NOP" value="0"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="8"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="275" lineStart="271" name="public void clearCanvas(Canvas canvas)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="0"/>
                                <Metric description="Nested Block Depth" name="NBD" value="1"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="0"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="5"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="1"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="304" lineStart="287" name="public void drawScreen(Canvas canvas)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="15"/>
                                <Metric description="Nested Block Depth" name="NBD" value="4"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="12"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="3"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="18"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="4"/>
                            </Metrics>
                        </Method>
                        <Method constructor="false" lineEnd="269" lineStart="261" name="public void onDraw(Canvas canvas)">
                            <Metrics>
                                <Metric description="System Complexity" name="Ci" value="1.0"/>
                                <Metric description="Data Complexity" name="Di" value="1.0"/>
                                <Metric description="Fan-in" name="Fin" value="0"/>
                                <Metric description="Fan-out" name="Fout" value="0"/>
                                <Metric description="Input/Output Variables" name="IOVars" value="1"/>
                                <Metric description="McClure's Complexity Metric" name="MCLC" value="1"/>
                                <Metric description="Nested Block Depth" name="NBD" value="2"/>
                                <Metric description="Number of Comparisons" name="NCOMP" value="0"/>
                                <Metric description="Number of Parameters" name="NOP" value="1"/>
                                <Metric description="Number of Control Variables" name="NVAR" value="1"/>
                                <Metric description="Structural Complexity" name="Si" value="0"/>
                                <Metric description="Total Lines of Code" name="TLOC" value="9"/>
                                <Metric description="McCabe Cyclomatic Complexity" name="VG" value="2"/>
                            </Metrics>
                        </Method>
                    </Methods>
                </Class>
            </Classes>
        </Package>
    </Packages>
</Project>
```