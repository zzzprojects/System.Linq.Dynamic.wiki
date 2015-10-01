This sample shows a technique for composing LINQ statements on the fly, dynamically, at run time. Please see the **[Dynamic Expressions](#Dynamic-Expressions)** section below.

See the [Connectivity](../Connectivity.html) note found in the root directory for the samples project if you are have trouble running the database samples.

Many of the LINQ samples require XML files and/or the version of the **Northwind** sample database that is located in the **Data** directory. By default the **Data** directory appears under the same parent folder as the other LINQ samples; therefore the path for the XML files and database file should be resolved automatically. Many of the sample files also require the **ObjectDumper** project.

#Dynamic Expressions

##Dynamic Expressions and Queries in LINQ

Database applications frequently rely on “Dynamic SQL”—queries that are constructed at run-time through program logic. The LINQ infrastructure supports similar capabilities through dynamic construction of expression trees using the classes in the System.Linq.Expressions namespace. Expression trees are an appropriate abstraction for a variety of scenarios, but for others a string-based representation may be more convenient. The [Dynamic Expression API](#Dynamic-Expression-API) extends the core LINQ API with that capability. The API is located in the Dynamic.cs source file and provides

*Dynamic parsing of strings to produce expression trees (the [ParseLambda](#The-ParseLambda-Methods) and [Parse](#The-Parse-Method) methods)
*Dynamic creation of “Data Classes” (the [<span class="SpellE">CreateClass</span>](#_Dynamic_Class_Creation) methods), and

<span style="font-family:
Symbol">·</span><span style="font-size:7.0pt;line-height:115%;font-family:&quot;Times New Roman&quot;,&quot;serif&quot;">        </span> <span class="GramE">Dynamic</span> string-based querying through LINQ providers (the [IQueryable extension methods](#_IQueryable_Extension_Methods)).

The Dynamic Expression API relies on a simple [expression language](#_Expression_Language) for formulating expressions and queries in strings.

# <a name="_Dynamic_Expression_API"></a><span style="mso-fareast-font-family:
&quot;Times New Roman&quot;">Dynamic Expression API</span>

<a name="_The_ParseLambda_Methods"></a>The Dynamic Expression API is brought into scope by using (importing) the <span class="SpellE"><span class="CodeFragment">System.Linq.Dynamic</span></span> namespace. Below is an example of applying the Dynamic Expression API to a LINQ to SQL data source.

<span class="SpellE"><span class="GramE"><span style="color:blue">var</span></span></span> query =  
    <span class="SpellE">db.Customers</span>.  
    <span class="GramE">Where(</span><span style="color:#A31515">"City = @0 and <span class="SpellE">Orders.Count</span> >= @1"</span>, <span style="color:#A31515">"London"</span>, 10).  
    <span class="SpellE"><span class="GramE">OrderBy</span></span><span class="GramE">(</span><span style="color:#A31515">"<span class="SpellE">CompanyName</span>"</span>).  
    <span class="GramE">Select(</span><span style="color:#A31515">"new(<span class="SpellE">CompanyName</span> as Name, Phone)"</span>);

Note that expressions in the query are strings that could have been dynamically constructed at run-time.

## <span style="mso-fareast-font-family:&quot;Times New Roman&quot;">The <span class="SpellE">ParseLambda</span> Methods</span>

The <span class="SpellE"><span class="CodeFragment">System.Linq.Dynamic.DynamicExpression</span></span> class defines the following overloaded <span class="SpellE"><span class="CodeFragment">ParseLambda</span></span> methods for dynamically parsing and creating lambda expressions.

<a name="ParseLambda1"></a><span class="GramE"><span style="color:blue">public</span></span> <span style="color:blue">static</span> <span class="SpellE"><span style="color:#2B91AF">LambdaExpression</span></span> <span class="SpellE">ParseLambda</span>(  
    <span class="SpellE"><span style="color:#2B91AF">ParameterExpression</span></span>[] parameters, <span style="color:#2B91AF">Type</span> <span class="SpellE">resultType</span>,  
    <span style="color:blue">string</span> expression, <span class="SpellE"><span style="color:blue">params</span></span> <span style="color:blue">object</span>[] values);

<a name="ParseLambda2"></a><span class="GramE"><span style="color:blue">public</span></span> <span style="color:blue">static</span> <span class="SpellE"><span style="color:#2B91AF">LambdaExpression</span></span> <span class="SpellE">ParseLambda</span>(  
    <span style="color:#2B91AF">Type</span> <span class="SpellE">argumentType</span>, <span style="color:#2B91AF">Type</span> <span class="SpellE">resultType</span>,  
    <span style="color:blue">string</span> expression, <span class="SpellE"><span style="color:blue">params</span></span> <span style="color:blue">object</span>[] values);

<a name="ParseLambda3"></a><span class="GramE"><span style="color:blue">public</span></span> <span style="color:blue">static</span> <span style="color:#2B91AF">Expression</span><<span class="SpellE"><span style="color:#2B91AF">Func</span></span><<span class="SpellE">TArgument</span>, <span class="SpellE">TResult</span>>>  
    <span class="SpellE">ParseLambda</span><<span class="SpellE">TArgument</span>, <span class="SpellE">TResult</span>>(  
        <span style="color:blue">string</span> expression, <span class="SpellE"><span style="color:blue">params</span></span> <span style="color:blue">object</span>[] values);

The [first](#ParseLambda1) <span class="SpellE"><span class="CodeFragment">ParseLambda</span></span> overload parses a lambda expression with the given <span class="CodeFragment">parameters</span> and <span class="CodeFragment">expression</span> body and returns an <span class="CodeFragment">Expression<<span class="SpellE">Func</span><…>></span> instance representing the result. If the <span class="SpellE"><span class="CodeFragment">resultType</span></span> parameter is non-null it specifies the required result type for the expression. The <span class="CodeFragment">values</span> parameter supplies zero or more [substitution values](#_Substitution_Values) that may be referenced in the expression.

<a name="LambdaExample1"></a>The example

<span class="SpellE"><span style="color:#2B91AF">ParameterExpression</span></span> x = <span class="SpellE"><span style="color:#2B91AF">Expression</span>.Parameter</span>(<span class="SpellE"><span style="color:blue">typeof</span></span>(<span class="SpellE"><span style="color:blue">int</span></span>), <span style="color:#A31515">"x"</span>);  
<span class="SpellE"><span style="color:#2B91AF">ParameterExpression</span></span> y = <span class="SpellE"><span style="color:#2B91AF">Expression</span>.Parameter</span>(<span class="SpellE"><span style="color:blue">typeof</span></span>(<span class="SpellE"><span style="color:blue">int</span></span>), <span style="color:#A31515">"y"</span>);  
<span class="SpellE"><span style="color:#2B91AF">LambdaExpression</span></span> e = <span class="SpellE"><span style="color:#2B91AF">DynamicExpression</span>.ParseLambda</span>(  
    <span style="color:blue">new</span> <span class="SpellE"><span style="color:#2B91AF">ParameterExpression</span></span>[] { x, y }, <span style="color:blue">null</span>, <span style="color:#A31515">"(x + y) * 2"</span>);

<span class="GramE">creates</span> and assigns an <span class="CodeFragment">Expression<<span class="SpellE">Func</span><<span class="SpellE">int</span>, <span class="SpellE">int</span>, <span class="SpellE">int</span>>></span> instance to <span class="CodeFragment">e</span> representing the expression <span class="CodeFragment">(x</span> <span class="CodeFragment">+</span> <span class="CodeFragment">y)</span> <span class="CodeFragment">*</span> <span class="CodeFragment">2</span>. If a required result type is specified, as in

<span class="SpellE"><span style="color:#2B91AF">LambdaExpression</span></span> e = <span class="SpellE"><span class="GramE"><span style="color:#2B91AF">DynamicExpression</span>.ParseLambda</span></span><span class="GramE">(</span>  
    <span style="color:blue">new</span> <span class="SpellE"><span style="color:#2B91AF">ParameterExpression</span></span>[] { x, y }, <span class="SpellE"><span style="color:blue">typeof</span></span>(<span style="color:blue">double</span>), <span style="color:#A31515">"(x + y) * 2"</span>);

<span class="GramE">the</span> parsing operation will include an [implicit conversion](#_Conversions) to the given result type, in this case yielding an <span class="CodeFragment">Expression<<span class="SpellE">Func</span><<span class="SpellE">int</span>, <span class="SpellE">int</span>, double>></span> instance.

The [second](#ParseLambda2) <span class="SpellE"><span class="CodeFragment">ParseLambda</span></span> overload parses a lambda expression with a single unnamed parameter of a specified <span class="SpellE"><span class="CodeFragment">argumentType</span></span>. This method corresponds to calling the first <span class="SpellE">ParseLambda</span> overload with a <span class="CodeFragment">parameters</span> argument containing a single <span class="SpellE"><span class="CodeFragment">ParameterExpression</span></span> with an empty or null <span class="CodeFragment">Name</span> property.

­When parsing a lambda expression with a single unnamed parameter, the members of the unnamed parameter are automatically in scope in the expression string, and the [current instance](#_Current_Instance) given by the unnamed parameter can be referenced in whole using the keyword <span class="CodeFragment">it</span>. The example

<span class="SpellE"><span style="color:#2B91AF">LambdaExpression</span></span> e = <span class="SpellE"><span class="GramE"><span style="color:#2B91AF">DynamicExpression</span>.ParseLambda</span></span><span class="GramE">(</span>  
    <span class="SpellE"><span style="color:blue">typeof</span></span>(<span style="color:#2B91AF">Customer</span>), <span class="SpellE"><span style="color:blue">typeof</span></span>(<span class="SpellE"><span style="color:blue">bool</span></span>),  
    <span style="color:#A31515">"City = @0 and <span class="SpellE">Orders.Count</span> >= @1"</span>,  
    <span style="color:#A31515">"London"</span>, 10);

<span class="GramE">creates</span> and assigns an <span class="CodeFragment">Expression<<span class="SpellE">Func</span><Customer, <span class="SpellE">bool</span>>></span> instance to <span class="CodeFragment">e</span>. Note that <span class="CodeFragment">City</span> and <span class="CodeFragment">Orders</span> are members of <span class="CodeFragment">Customer</span> that are automatically in scope. Also note the use of [substitution values](#_Substitution_Values) to supply the constant values <span class="CodeFragment">"London"</span> and <span class="CodeFragment">10</span>.

The [third](#ParseLambda3) <span class="SpellE"><span class="CodeFragment">ParseLambda</span></span> overload is a <span class="SpellE">genericly</span> typed version of the second overload. The example below produces the same <span class="CodeFragment">Expression<<span class="SpellE">Func</span><Customer, <span class="SpellE">bool</span>>></span> instance as the example above, but is statically typed to that exact type.

<span style="color:#2B91AF">Expression</span><<span class="SpellE"><span style="color:#2B91AF">Func</span></span><<span style="color:#2B91AF">Customer</span>, <span class="SpellE"><span style="color:blue">bool</span></span>>> e =  
    <span class="SpellE"><span style="color:#2B91AF">DynamicExpression</span>.ParseLambda</span><<span style="color:#2B91AF">Customer</span>, <span class="SpellE"><span style="color:blue">bool</span></span><span class="GramE">>(</span>  
        <span style="color:#A31515">"City = @0 and <span class="SpellE">Orders.Count</span> >= @1"</span>,  
        <span style="color:#A31515">"London"</span>, 10);

## <a name="_The_Parse_Method"></a><span style="mso-fareast-font-family:&quot;Times New Roman&quot;">The Parse Method</span>

The <span class="SpellE"><span class="CodeFragment">System.Linq.Dynamic.DynamicExpression</span></span> class defines the following method for parsing and creating expression tree fragments.

<span class="GramE"><span style="color:blue">public</span></span> <span style="color:blue">static</span> <span style="color:#2B91AF">Expression</span> Parse(<span style="color:#2B91AF">Type</span> <span class="SpellE">resultType</span>, <span style="color:blue">string</span> expression,  
    <span class="SpellE"><span style="color:blue">params</span></span> <span style="color:blue">object</span>[] values);

The Parse method parses the given <span class="CodeFragment">expression</span> and returns an expression tree. If the <span class="SpellE"><span class="CodeFragment">resultType</span></span> parameter is non-null it specifies the required result type of the expression. The <span class="CodeFragment">values</span> parameter supplies zero or more [substitution values](#_Substitution_Values) that may be referenced in the expression.

Unlike the <span class="SpellE"><span class="CodeFragment">ParseLambda</span></span> methods, the <span class="CodeFragment">Parse</span> method returns an “unbound” expression tree fragment. The following example uses <span class="GramE"><span class="CodeFragment">Parse</span></span> to produce the same result as a [previous example](#LambdaExample1):

<span class="SpellE"><span style="color:#2B91AF">ParameterExpression</span></span> x = <span class="SpellE"><span style="color:#2B91AF">Expression</span>.Parameter</span>(<span class="SpellE"><span style="color:blue">typeof</span></span>(<span class="SpellE"><span style="color:blue">int</span></span>), <span style="color:#A31515">"x"</span>);  
<span class="SpellE"><span style="color:#2B91AF">ParameterExpression</span></span> y = <span class="SpellE"><span style="color:#2B91AF">Expression</span>.Parameter</span>(<span class="SpellE"><span style="color:blue">typeof</span></span>(<span class="SpellE"><span style="color:blue">int</span></span>), <span style="color:#A31515">"y"</span>);  
<span style="color:#2B91AF">Dictionary</span><<span style="color:blue">string</span>, <span style="color:blue">object</span>> symbols = <span style="color:blue">new</span> <span style="color:#2B91AF">Dictionary</span><<span style="color:blue">string</span>, <span style="color:blue">object</span>>();  
<span class="SpellE">symbols.Add</span>(<span style="color:#A31515">"x"</span>, x);  
<span class="SpellE">symbols.Add</span>(<span style="color:#A31515">"y"</span>, y);  
<span style="color:#2B91AF">Expression</span> body = <span class="SpellE"><span style="color:#2B91AF">DynamicExpression</span>.Parse</span>(<span style="color:blue">null</span>, <span style="color:#A31515">"(x + y) * 2"</span>, symbols);  
<span class="SpellE"><span style="color:#2B91AF">LambdaExpression</span></span> e = <span class="SpellE"><span style="color:#2B91AF">Expression</span>.Lambda</span>(  
    body, <span style="color:blue">new</span> <span class="SpellE"><span style="color:#2B91AF">ParameterExpression</span></span>[] { x, y });

Note the use of a <span class="CodeFragment">Dictionary<string, object></span> to provide a dictionary of named [substitution values](#_Substitution_Values) that can be referenced in the expression.

## <a name="_Substitution_Values"></a><span style="mso-fareast-font-family:
&quot;Times New Roman&quot;">Substitution Values</span>

Several methods in the Dynamic Expression API permit _<span style="font-family:&quot;Calibri&quot;,&quot;sans-serif&quot;">substitution values</span>_ to be specified through a parameter array. Substitution values are referenced in an expression using [identifiers](#_Identifiers) of the form <span class="CodeFragment">@x</span>, where <span class="CodeFragment">x</span> is an index into the parameter array. The last element of the parameter array may be an object that implements <span class="SpellE"><span class="CodeFragment">IDictionary</span></span><span class="CodeFragment"><string, object></span>. If so, this dictionary is used to map identifiers to substitution values during parsing.

An identifier that references a substitution value is processed as follows:

<span style="font-family:
Symbol">·</span><span style="font-size:7.0pt;line-height:115%;font-family:&quot;Times New Roman&quot;,&quot;serif&quot;">        </span> <span class="GramE">If</span> the value is of type <span class="SpellE"><span class="CodeFragment">System.Linq.Expressions.LambdaExpression</span></span>, the identifier must occur as part of a [dynamic lambda invocation](#_Dynamic_Expression_Invocation). This allows composition of dynamic lambda expressions.

<span style="font-family:
Symbol">·</span><span style="font-size:7.0pt;line-height:115%;font-family:&quot;Times New Roman&quot;,&quot;serif&quot;">        </span> Otherwise, if the value is of type <span class="SpellE"><span class="CodeFragment">System.Linq.Expressions.Expression</span></span>, the given expression is substituted for the identifier.

<span style="font-family:
Symbol">·</span><span style="font-size:7.0pt;line-height:115%;font-family:&quot;Times New Roman&quot;,&quot;serif&quot;">        </span> Otherwise, the <span class="SpellE"><span class="CodeFragment">Expression.Constant</span></span> <span class="CodeFragment"></span> method is used to create a constant expression from the value which is then substituted for the identifier.

## <a name="_Dynamic_Class_Creation"></a><a name="_Dynamic_Data_Classes"></a><span style="mso-fareast-font-family:&quot;Times New Roman&quot;">Dynamic Data Classes</span>

A data class is a class that contains only data members. The <span class="SpellE"><span class="CodeFragment">System.Linq.Dynamic.DynamicExpression</span></span> class defines the following methods for dynamically creating data classes.

<span class="GramE"><span style="color:blue">public</span></span> <span style="color:blue">static</span> <span style="color:#2B91AF">Type</span> <span class="SpellE">CreateClass</span>(<span class="SpellE"><span style="color:blue">params</span></span> <span class="SpellE"><span style="color:#2B91AF">DynamicProperty</span></span>[] properties);

<span class="GramE"><span style="color:blue">public</span></span> <span style="color:blue">static</span> <span style="color:#2B91AF">Type</span> <span class="SpellE">CreateClass</span>(<span class="SpellE"><span style="color:#2B91AF">IEnumerable</span></span><<span class="SpellE"><span style="color:#2B91AF">DynamicProperty</span></span>> properties);

The <span class="SpellE"><span class="CodeFragment">CreateClass</span></span> method creates a new data class with a given set of public properties and returns the <span class="SpellE"><span class="CodeFragment">System.Type</span></span> object for the newly created class. If a data class with an identical sequence of properties has already been created, the <span class="SpellE"><span class="CodeFragment">System.Type</span></span> object for this class is returned.

Data classes implement private instance variables and read/write property <span class="SpellE">accessors</span> for the specified properties. Data classes also override the <span class="CodeFragment">Equals</span> and <span class="SpellE"><span class="CodeFragment">GetHashCode</span></span> members to implement by-value equality.

Data classes are created in an in-memory assembly in the current application domain. All data classes inherit from <span class="SpellE"><span class="CodeFragment">System.Linq.Dynamic.DynamicClass</span></span> and are given automatically generated names that should be considered private (the names will be unique within the application domain but not across multiple invocations of the application). Note that once created, a data class stays in memory for the lifetime of the current application domain. There is currently no way to unload a dynamically created data class.

The dynamic expression parser uses the <span class="SpellE"><span class="CodeFragment">CreateClass</span></span> methods to generate classes from [data object initializers](#_Anonymous_Object_Initializer). This feature in turn is often used with the dynamic <span class="CodeFragment">Select</span> method to create projections.

The example below uses <span class="SpellE"><span class="CodeFragment">CreateClass</span></span> to create a data class with two properties, <span class="CodeFragment">Name</span> and <span class="CodeFragment">Birthday</span>, and then uses .NET reflection to create an instance of the class and assign values to the properties.

<span class="SpellE"><span style="color:#2B91AF">DynamicProperty</span></span>[] props = <span style="color:blue">new</span> <span class="SpellE"><span style="color:#2B91AF">DynamicProperty</span></span>[] {  
    <span style="color:blue">new</span> <span class="SpellE"><span style="color:#2B91AF">DynamicProperty</span></span>(<span style="color:#A31515">"Name"</span>, <span class="SpellE"><span style="color:blue">typeof</span></span>(<span style="color:blue">string</span>)),  
    <span style="color:blue">new</span> <span class="SpellE"><span style="color:#2B91AF">DynamicProperty</span></span>(<span style="color:#A31515">"Birthday"</span>, <span class="SpellE"><span style="color:blue">typeof</span></span>(<span class="SpellE"><span style="color:#2B91AF">DateTime</span></span>)) };  
<span style="color:#2B91AF">Type</span> <span class="SpellE">type</span> = <span class="SpellE"><span style="color:#2B91AF">DynamicExpression</span>.CreateClass</span>(props);  
<span style="color:blue">object</span> <span class="SpellE">obj</span> = <span class="SpellE"><span style="color:#2B91AF">Activator</span>.CreateInstance</span>(type);  
<span class="SpellE">t.GetProperty</span>(<span style="color:#A31515">"Name"</span>).<span class="SpellE">SetValue</span>(<span class="SpellE">obj</span>, <span style="color:#A31515">"Albert"</span>, <span style="color:blue">null</span>);  
<span class="SpellE">t.GetProperty</span>(<span style="color:#A31515">"Birthday"</span>).<span class="SpellE">SetValue</span>(<span class="SpellE">obj</span>, <span style="color:blue">new</span> <span class="SpellE"><span style="color:#2B91AF">DateTime</span></span>(1879, 3, 14), <span style="color:blue">null</span>);  
<span class="SpellE"><span style="color:#2B91AF">Console</span>.WriteLine</span>(<span class="SpellE">obj</span>);

## <a name="_IQueryable_Extension_Methods"></a><span style="mso-fareast-font-family:
&quot;Times New Roman&quot;">IQueryable Extension Methods</span>

The <span class="SpellE"><span class="CodeFragment">System.Linq.Dynamic.DynamicQueryable</span></span> class implements the following extension methods for dynamically querying objects that implement the <span class="CodeFragment">IQueryable<T></span> interface.

<span class="GramE"><span style="color:blue">public</span></span> <span style="color:blue">static</span> <span style="color:#2B91AF">IQueryable</span> Where(<span style="color:blue">this</span> <span style="color:#2B91AF">IQueryable</span> source,  
    <span style="color:blue">string</span> predicate, <span class="SpellE"><span style="color:blue">params</span></span> <span style="color:blue">object</span>[] values);

<span class="GramE"><span style="color:blue">public</span></span> <span style="color:blue">static</span> <span style="color:#2B91AF">IQueryable</span><T> Where<T>(<span style="color:blue">this</span> <span style="color:#2B91AF">IQueryable</span><T> source,  
    <span style="color:blue">string</span> predicate, <span class="SpellE"><span style="color:blue">params</span></span> <span style="color:blue">object</span>[] values);

<span class="GramE"><span style="color:blue">public</span></span> <span style="color:blue">static</span> <span style="color:#2B91AF">IQueryable</span> Select(<span style="color:blue">this</span> <span style="color:#2B91AF">IQueryable</span> source,  
    <span style="color:blue">string</span> selector, <span class="SpellE"><span style="color:blue">params</span></span> <span style="color:blue">object</span>[] values);

<span class="GramE"><span style="color:blue">public</span></span> <span style="color:blue">static</span> <span style="color:#2B91AF">IQueryable</span> <span class="SpellE">OrderBy</span>(<span style="color:blue">this</span> <span style="color:#2B91AF">IQueryable</span> source,  
    <span style="color:blue">string</span> ordering, <span class="SpellE"><span style="color:blue">params</span></span> <span style="color:blue">object</span>[] values);

<span class="GramE"><span style="color:blue">public</span></span> <span style="color:blue">static</span> <span style="color:#2B91AF">IQueryable</span><T> <span class="SpellE">OrderBy</span><T>(<span style="color:blue">this</span> <span style="color:#2B91AF">IQueryable</span><T> source,  
    <span style="color:blue">string</span> ordering, <span class="SpellE"><span style="color:blue">params</span></span> <span style="color:blue">object</span>[] values);

<span class="GramE"><span style="color:blue">public</span></span> <span style="color:blue">static</span> <span style="color:#2B91AF">IQueryable</span> Take(<span style="color:blue">this</span> <span style="color:#2B91AF">IQueryable</span> source, <span class="SpellE"><span style="color:blue">int</span></span> count);

<span class="GramE"><span style="color:blue">public</span></span> <span style="color:blue">static</span> <span style="color:#2B91AF">IQueryable</span> Skip(<span style="color:blue">this</span> <span style="color:#2B91AF">IQueryable</span> source, <span class="SpellE"><span style="color:blue">int</span></span> count);

<span class="GramE"><span style="color:blue">public</span></span> <span style="color:blue">static</span> <span style="color:#2B91AF">IQueryable</span> <span class="SpellE">GroupBy</span>(<span style="color:blue">this</span> <span style="color:#2B91AF">IQueryable</span> source,  
    <span style="color:blue">string</span> <span class="SpellE">keySelector</span>, <span style="color:blue">string</span> <span class="SpellE">elementSelector</span>, <span class="SpellE"><span style="color:blue">params</span></span> <span style="color:blue">object</span>[] values);

<span class="GramE"><span style="color:blue">public</span></span> <span style="color:blue">static</span> <span class="SpellE"><span style="color:blue">bool</span></span> Any(<span style="color:blue">this</span> <span style="color:#2B91AF">IQueryable</span> source);

<span class="GramE"><span style="color:blue">public</span></span> <span style="color:blue">static</span> <span class="SpellE"><span style="color:blue">int</span></span> Count(<span style="color:blue">this</span> <span style="color:#2B91AF">IQueryable</span> source);

These methods correspond to their <span class="SpellE"><span class="CodeFragment">System.Linq.Queryable</span></span> counterparts, except that they operate on <span class="CodeFragment">IQueryable</span> instead of <span class="CodeFragment">IQueryable<T></span> and use strings instead of lambda expressions to express predicates, selectors, and orderings. <span class="CodeFragment">IQueryable</span> is the non-generic base interface for <span class="CodeFragment">IQueryable<T></span>, so the methods can be used even when <span class="CodeFragment">T</span> isn’t known on beforehand, i.e. when the source of a query is dynamically determined. (Note that because a dynamic predicate or ordering does not affect the result type, generic overloads are provided for <span class="CodeFragment">Where</span> and <span class="SpellE"><span class="CodeFragment">OrderBy</span></span> in order to preserve strong typing when possible.)

The <span class="CodeFragment">predicate</span>, <span class="CodeFragment">selector</span>, <span class="CodeFragment">ordering</span>, <span class="SpellE"><span class="CodeFragment">keySelector</span></span>, and <span class="SpellE"><span class="CodeFragment">elementSelector</span></span> parameters are strings containing expressions written in the [expression language](#_Expression_Language). In the expression strings, the members of the [current instance](#_Current_Instance) are automatically in scope and the instance itself can be referenced using the keyword <span class="CodeFragment">it</span>.

The <span class="SpellE"><span class="CodeFragment">OrderBy</span></span> method permits a sequence of orderings to be specified, separated by commas. Each ordering may optionally be followed by <span class="SpellE"><span class="CodeFragment">asc</span></span> or <span class="CodeFragment">ascending</span> to indicate ascending <span class="GramE">order,</span> or <span class="SpellE"><span class="CodeFragment">desc</span></span> or <span class="CodeFragment">descending</span> to indicate descending order. The default order is ascending. The example

<span class="SpellE"><span class="GramE">products.OrderBy</span></span><span class="GramE">(</span><span style="color:#A31515">"<span class="SpellE">Category.CategoryName</span>, <span class="SpellE">UnitPrice</span> descending"</span>);

<span class="GramE">orders</span> a sequence of products by ascending category name and, within each category, descending unit price.

## <span style="mso-fareast-font-family:&quot;Times New Roman&quot;">The <span class="SpellE">ParseException</span> Class</span>

The Dynamic Expression API reports parsing errors using the <span class="SpellE"><span class="CodeFragment">System.Linq.Dynamic.ParseException</span></span> class. The <span class="CodeFragment">Position</span> property of the <span class="SpellE"><span class="CodeFragment">ParseException</span></span> class gives the character index in the expression string at which the parsing error occurred.

# <a name="_Expression_Language"></a><span style="mso-fareast-font-family:
&quot;Times New Roman&quot;">Expression Language</span>

The expression language implemented by the Dynamic Expression API provides a simple and convenient way of writing expressions that can be parsed into LINQ expression trees. The language supports most of the constructs of expression trees, but it is by no means a complete query or programming language. In particular, the expression language does not support statements or declarations.

The expression language is designed to be familiar to C#, VB, and SQL users. For this reason, some operators are present in multiple forms, such as <span class="CodeFragment">&&</span> and <span class="SpellE"><span class="CodeFragment">and</span></span>.

## <a name="_Identifiers"></a><span style="mso-fareast-font-family:&quot;Times New Roman&quot;">Identifiers</span>

An Identifier consists of a letter or underscore followed by any number of letters, digits, or underscores. In order to reference an identifier with the same spelling as a keyword, the identifier must be prefixed with a single @ character. Some examples of identifiers:

<span class="GramE">x</span>   Hello   m_1   @true   @String

Identifiers of the from @x, where x is an integral number greater than or equal to zero, are used to denote the [substitution values](#_Substitution_Values), if any, that were passed to the expression parser. For example:

<span class="SpellE"><span class="GramE">customers.Where</span></span><span class="GramE">(</span><span style="color:#A31515">"Country = @0"</span>, country);

Casing is not significant in identifiers or keywords.

## <span style="mso-fareast-font-family:&quot;Times New Roman&quot;">Literals</span>

The expression language supports integer, real, string, and character literals.

An _<span style="font-family:&quot;Calibri&quot;,&quot;sans-serif&quot;">integer literal</span>_ consists of a sequence of digits. The type of an integer literal is the first of the types <span class="CodeFragment">Int32</span>, <span class="CodeFragment">UInt32</span>, <span class="CodeFragment">Int64</span>, or <span class="CodeFragment">UInt64</span> that can represent the given value. An integer literal implicitly converts to any other [numeric type](#NumericTypes) provided the number is in the range of that type. Some examples of integer literals:

0   123   10000

A _<span style="font-family:&quot;Calibri&quot;,&quot;sans-serif&quot;">real literal</span>_ consists of an integral part followed by a fractional part and/or an exponent. The integral part is a sequence of one or more digits. The fractional part is a decimal point followed by one or more digits. The exponent is the letter <span class="CodeFragment">e</span> or <span class="CodeFragment">E</span> followed by an optional <span class="CodeFragment">+</span> or <span class="CodeFragment">–</span> sign followed by one or more digits. The type of a real literal is <span class="GramE"><span class="CodeFragment">Double</span></span>. A real literal implicitly converts to any other [real type](#RealTypes) provided the number is in the range of that type. Some examples of real literals:

1.0   2.25   10000.0   1e0   1e10   1.2345E-4

A _<span style="font-family:&quot;Calibri&quot;,&quot;sans-serif&quot;">string literal</span>_ consists of zero or more characters enclosed in double quotes. Inside a string literal, a double quote is written as two consecutive double quotes. The type of a string literal is <span class="CodeFragment">String</span>. Some examples of string literals:

"<span class="GramE">hello</span>"   ""    """quoted"""   "'"

A _<span style="font-family:&quot;Calibri&quot;,&quot;sans-serif&quot;">character literal</span>_ consists of a single character enclosed in single quotes. Inside a character literal, a single quote is written as two consecutive single quotes. The type of a character literal is <span class="CodeFragment">Char</span>. Some examples of character literals:

'A'   '1'   ''''   '"'

## <span style="mso-fareast-font-family:&quot;Times New Roman&quot;">Constants</span>

The predefined constants <span class="CodeFragment">true</span> and <span class="CodeFragment">false</span> denote the two values of the type <span class="CodeFragment">Boolean</span>.

The predefined constant <span class="CodeFragment">null</span> denotes a null reference. The <span class="CodeFragment">null</span> constant is of type <span class="CodeFragment">Object</span>, but is also implicitly convertible to any reference type.

## <a name="_Predefined_types"></a><a name="_Types"></a><span style="mso-fareast-font-family:&quot;Times New Roman&quot;">Types</span>

The expression language defines the following _<span style="font-family:&quot;Calibri&quot;,&quot;sans-serif&quot;">primitive types</span>_:

<span class="CodeFragment">Object</span>                <span class="CodeFragment">Boolean</span>             <span class="CodeFragment">Char</span>                     <span class="CodeFragment">String</span>                <span class="SpellE"><span class="CodeFragment">SByte</span></span>                   <span class="CodeFragment">Byte</span>  
<span class="CodeFragment">Int16</span>                   <span class="CodeFragment">UInt16</span>                <span class="CodeFragment">Int32</span>                   <span class="CodeFragment">UInt32</span>                <span class="CodeFragment">Int64</span>                   <span class="CodeFragment">UInt64</span>  
<span class="CodeFragment">Decimal     Single</span>                <span class="CodeFragment">Double</span>                <span class="SpellE"><span class="CodeFragment">DateTime</span></span>           <span class="SpellE"><span class="CodeFragment">TimeSpan</span></span>           <span class="SpellE"><span class="CodeFragment">Guid</span></span>

The primitive types correspond to the similarly named types in the System namespace of the .NET Framework Base Class Library. The expression language also defines a set of _<span style="font-family:&quot;Calibri&quot;,&quot;sans-serif&quot;">accessible types</span>_ consisting of the primitive types and the following types from the System namespace:

<span class="CodeFragment">Math</span>                     <span class="CodeFragment">Convert</span>

The accessible types are the only types that can be explicitly referenced in expressions, and method invocations in the expression language are restricted to methods declared in the accessible types.

The <span class="SpellE">_<span style="font-family:&quot;Calibri&quot;,&quot;sans-serif&quot;">nullable</span>_</span>_ <span style="font-family:&quot;Calibri&quot;,&quot;sans-serif&quot;">form</span>_ of a value type is referenced by writing <span class="GramE">a <span class="CodeFragment">?</span></span> <span class="GramE">after</span> the type name. <span class="GramE">For example, <span class="CodeFragment">Int32?</span></span> <span class="GramE">denotes</span> the <span class="SpellE">nullable</span> form of <span class="CodeFragment">Int32</span>.

<a name="IntegralTypes"></a>The non-<span class="SpellE">nullable</span> and <span class="SpellE">nullable</span> forms of the types <span class="SpellE"><span class="CodeFragment">SByte</span></span>, <span class="CodeFragment">Byte</span>, <span class="CodeFragment">Int16</span>, <span class="CodeFragment">UInt16</span>, <span class="CodeFragment">Int32</span>, <span class="CodeFragment">UInt32</span>, <span class="CodeFragment">Int64</span>, and <span class="CodeFragment">UInt64</span> are collectively called the _<span style="font-family:&quot;Calibri&quot;,&quot;sans-serif&quot;">integral types</span>_.

<a name="_Conversions"></a><a name="RealTypes"></a>The non-<span class="SpellE">nullable</span> and <span class="SpellE">nullable</span> forms of the types <span class="CodeFragment">Single</span>, <span class="CodeFragment">Double</span>, and <span class="CodeFragment">Decimal</span> are collectively called the _<span style="font-family:&quot;Calibri&quot;,&quot;sans-serif&quot;">real types</span>_.

<a name="NumericTypes"></a>The integral types and real types are collectively called the _<span style="font-family:&quot;Calibri&quot;,&quot;sans-serif&quot;">numeric types</span>_.

## <a name="_Conversions_1"></a><span style="mso-fareast-font-family:&quot;Times New Roman&quot;">Conversions</span>

The following conversions are implicitly performed by the expression language:

<span style="font-family:
Symbol">·</span><span style="font-size:7.0pt;line-height:115%;font-family:&quot;Times New Roman&quot;,&quot;serif&quot;">        </span> <span class="GramE">From</span> the <span class="SpellE">the</span> <span class="CodeFragment">null</span> literal to any reference type or <span class="SpellE">nullable</span> type.

<span style="font-family:
Symbol">·</span><span style="font-size:7.0pt;line-height:115%;font-family:&quot;Times New Roman&quot;,&quot;serif&quot;">        </span> <span class="GramE">From</span> an integer literal to an [integral type](#IntegralTypes) or [real type](#RealTypes) provided the number is within the range of that type.

<span style="font-family:
Symbol">·</span><span style="font-size:7.0pt;line-height:115%;font-family:&quot;Times New Roman&quot;,&quot;serif&quot;">        </span> <span class="GramE">From</span> a real literal to a [real type](#RealTypes) provided the number is within the range of that type.

<span style="font-family:
Symbol">·</span><span style="font-size:7.0pt;line-height:115%;font-family:&quot;Times New Roman&quot;,&quot;serif&quot;">        </span> <span class="GramE">From</span> a string literal to an <span class="SpellE">enum</span> type provided the string literal contains the name of a member of that <span class="SpellE">enum</span> type.

<span style="font-family:
Symbol">·</span><span style="font-size:7.0pt;line-height:115%;font-family:&quot;Times New Roman&quot;,&quot;serif&quot;">        </span> <span class="GramE">From</span> a source type that is assignment compatible with the target type according to the <span class="SpellE"><span class="CodeFragment">Type.IsAssignableFrom</span></span> method in .NET.

<span style="font-family:
Symbol">·</span><span style="font-size:7.0pt;line-height:115%;font-family:&quot;Times New Roman&quot;,&quot;serif&quot;">        </span> <span class="GramE">From</span> a non-<span class="SpellE">nullable</span> value type to the <span class="SpellE">nullable</span> form of that value type.

<span style="font-family:
Symbol">·</span><span style="font-size:7.0pt;line-height:115%;font-family:&quot;Times New Roman&quot;,&quot;serif&quot;">        </span> <span class="GramE">From</span> a [numeric type](#NumericTypes) to another numeric type with greater range.

The expression language permits explicit conversions using the syntax <span class="GramE">_type_<span class="CodeFragment">(</span></span><span class="SpellE">_expr_</span><span class="CodeFragment">)</span>, where _type_ is a type name optionally followed by <span class="CodeFragment">?</span> <span class="GramE">and</span> <span class="SpellE">_expr_</span> is an expression. This syntax may be used to perform the following conversions:

<span style="font-family:
Symbol">·</span><span style="font-size:7.0pt;line-height:115%;font-family:&quot;Times New Roman&quot;,&quot;serif&quot;">        </span> <span class="GramE">Between</span> two types provided <span class="SpellE"><span class="CodeFragment">Type.IsAssignableFrom</span></span> is true in one or both directions.

<span style="font-family:
Symbol">·</span><span style="font-size:7.0pt;line-height:115%;font-family:&quot;Times New Roman&quot;,&quot;serif&quot;">        </span> <span class="GramE">Between</span> two types provided one or both are interface types.

<span style="font-family:
Symbol">·</span><span style="font-size:7.0pt;line-height:115%;font-family:&quot;Times New Roman&quot;,&quot;serif&quot;">        </span> <span class="GramE">Between</span> the <span class="SpellE">nullable</span> and non-<span class="SpellE">nullable</span> forms of any value type.

<span style="font-family:
Symbol">·</span><span style="font-size:7.0pt;line-height:115%;font-family:&quot;Times New Roman&quot;,&quot;serif&quot;">        </span> Between any two types belonging to the set consisting of <span class="SpellE"><span class="CodeFragment">SByte</span></span>, <span class="CodeFragment">Byte</span>, <span class="CodeFragment">Int16</span>, <span class="CodeFragment">UInt16</span>, <span class="CodeFragment">Int32</span>, <span class="CodeFragment">UInt32</span>, <span class="CodeFragment">Int64</span>, <span class="CodeFragment">UInt64</span>, <span class="CodeFragment">Decimal</span>, <span class="CodeFragment">Single</span>, <span class="CodeFragment">Double</span>, <span class="CodeFragment">Char</span>, any <span class="SpellE">enum</span> type, as well as the <span class="SpellE">nullable</span> forms of those types.

## <span style="mso-fareast-font-family:&quot;Times New Roman&quot;">Operators</span>

The table below shows the operators supported by the expression language in order of precedence from highest to lowest. Operators in the same category have equal precedence. In the table, <span class="CodeFragment">x</span>, <span class="CodeFragment">y</span>, and <span class="CodeFragment">z</span> denote expressions, <span class="CodeFragment">T</span> denotes a [type](#_Types), and <span class="CodeFragment">m</span> denotes a member.

<table class="MsoNormalTable" border="0" cellspacing="0" cellpadding="0" style="margin-left:.25in;border-collapse:collapse;mso-yfti-tbllook:1184;
 mso-padding-alt:0in 0in 0in 0in">

<thead>

<tr style="mso-yfti-irow:0;mso-yfti-firstrow:yes">

<td width="103" valign="top" style="width:77.4pt;border:solid black 1.0pt;
   background:#D9D9D9;padding:0in 5.4pt 0in 5.4pt">

**Category**

</td>

<td width="108" valign="top" style="width:81.0pt;border:solid black 1.0pt;
   border-left:none;background:#D9D9D9;padding:0in 5.4pt 0in 5.4pt">

**Expression**

</td>

<td width="354" valign="top" style="width:265.5pt;border:solid black 1.0pt;
   border-left:none;background:#D9D9D9;padding:0in 5.4pt 0in 5.4pt">

**Description**

</td>

</tr>

</thead>

<tbody>

<tr style="mso-yfti-irow:1">

<td width="103" rowspan="10" valign="top" style="width:77.4pt;border:solid black 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt">

Primary

</td>

<td width="108" valign="top" style="width:81.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

<span class="SpellE"><span class="CodeFragment">x.m</span></span>

</td>

<td width="354" valign="top" style="width:265.5pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

Instance field or instance property access. Any public field or property can be accessed.

</td>

</tr>

<tr style="mso-yfti-irow:2">

<td width="108" valign="top" style="width:81.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

<span class="SpellE"><span class="GramE"><span class="CodeFragment">x.m</span></span></span><span class="GramE"><span class="CodeFragment">(</span></span><span class="CodeFragment">…)</span>

</td>

<td width="354" valign="top" style="width:265.5pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

Instance [method invocation](#_Constructor_and_Method). The method must be public and must be declared in an [accessible type](#_Predefined_types).

</td>

</tr>

<tr style="mso-yfti-irow:3">

<td width="108" valign="top" style="width:81.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

<span class="GramE"><span class="CodeFragment">x[</span></span><span class="CodeFragment">…]</span>

</td>

<td width="354" valign="top" style="width:265.5pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

Array or indexer access. Multi-dimensional arrays are not supported.

</td>

</tr>

<tr style="mso-yfti-irow:4">

<td width="108" valign="top" style="width:81.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

<span class="SpellE"><span class="CodeFragment">T.m</span></span>

</td>

<td width="354" valign="top" style="width:265.5pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

Static field or static property access. Any public field or property can be accessed.

</td>

</tr>

<tr style="mso-yfti-irow:5">

<td width="108" valign="top" style="width:81.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

<span class="SpellE"><span class="GramE"><span class="CodeFragment">T.m</span></span></span><span class="GramE"><span class="CodeFragment">(</span></span><span class="CodeFragment">…)</span>

</td>

<td width="354" valign="top" style="width:265.5pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

Static [method invocation](#_Anonymous_Object_Creation). The method must be public and must be declared in an [accessible type](#_Predefined_types).

</td>

</tr>

<tr style="mso-yfti-irow:6">

<td width="108" valign="top" style="width:81.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

<span class="GramE"><span class="CodeFragment">T(</span></span><span class="CodeFragment">…)</span>

</td>

<td width="354" valign="top" style="width:265.5pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

[Explicit conversion](#_Conversions) or [constructor invocation](#_Anonymous_Object_Creation). Note that <span class="CodeFragment">new</span> is not required in front of a constructor invocation.

</td>

</tr>

<tr style="mso-yfti-irow:7">

<td width="108" valign="top" style="width:81.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

<span class="GramE"><span class="CodeFragment">new(</span></span><span class="CodeFragment">…)</span>

</td>

<td width="354" valign="top" style="width:265.5pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

[Data object <span class="SpellE">initializer</span>](#_Data_Object_Initializer). This construct can be used to perform dynamic projections.

</td>

</tr>

<tr style="mso-yfti-irow:8">

<td width="108" valign="top" style="width:81.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

<span class="CodeFragment">it</span>

</td>

<td width="354" valign="top" style="width:265.5pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

[Current instance](#_Current_Instance). In contexts where members of a current object are implicitly in scope, <span class="CodeFragment">it</span> is used to refer to the entire object itself.

</td>

</tr>

<tr style="mso-yfti-irow:9">

<td width="108" valign="top" style="width:81.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

<span class="GramE"><span class="CodeFragment">x(</span></span><span class="CodeFragment">…)</span>

</td>

<td width="354" valign="top" style="width:265.5pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

[Dynamic lambda invocation](#_Dynamic_Expression_Invocation). Used to reference another dynamic lambda expression.

</td>

</tr>

<tr style="mso-yfti-irow:10">

<td width="108" valign="top" style="width:81.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

<span class="SpellE"><span class="CodeFragment">iif</span></span><span class="CodeFragment">(x,</span> <span class="CodeFragment">y,</span> <span class="CodeFragment">z)</span>

</td>

<td width="354" valign="top" style="width:265.5pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

Conditional expression. Alternate syntax for <span class="GramE"><span class="CodeFragment">x</span> <span class="CodeFragment">?</span></span> <span class="CodeFragment">y</span> <span class="CodeFragment">:</span> <span class="CodeFragment">z</span>.

</td>

</tr>

<tr style="mso-yfti-irow:11">

<td width="103" rowspan="2" valign="top" style="width:77.4pt;border:solid black 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt">

Unary

</td>

<td width="108" valign="top" style="width:81.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

<span class="CodeFragment">-x</span>

</td>

<td width="354" valign="top" style="width:265.5pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

Negation. Supported types are <span class="CodeFragment">Int32</span>, <span class="CodeFragment">Int64</span>, <span class="CodeFragment">Decimal</span>, <span class="CodeFragment">Single</span>, and <span class="CodeFragment">Double</span>.

</td>

</tr>

<tr style="mso-yfti-irow:12">

<td width="108" valign="top" style="width:81.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

<span class="CodeFragment">!x</span>

<span class="CodeFragment">not x</span>

</td>

<td width="354" valign="top" style="width:265.5pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

Logical negation. Operand must be <span class="GramE">of</span> type <span class="CodeFragment">Boolean</span>.

</td>

</tr>

<tr style="mso-yfti-irow:13">

<td width="103" rowspan="3" valign="top" style="width:77.4pt;border:solid black 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt">

Multiplicative

</td>

<td width="108" valign="top" style="width:81.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

<span class="CodeFragment">x * y</span>

</td>

<td width="354" valign="top" style="width:265.5pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

Multiplication. Supported types are <span class="CodeFragment">Int32</span>, <span class="CodeFragment">UInt32</span>, <span class="CodeFragment">Int64</span>, <span class="CodeFragment">UInt64</span>, <span class="CodeFragment">Decimal</span>, <span class="CodeFragment">Single</span>, and <span class="CodeFragment">Double</span>.

</td>

</tr>

<tr style="mso-yfti-irow:14">

<td width="108" valign="top" style="width:81.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

<span class="CodeFragment">x / y</span>

</td>

<td width="354" valign="top" style="width:265.5pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

Division. Supported types are <span class="CodeFragment">Int32</span>, <span class="CodeFragment">UInt32</span>, <span class="CodeFragment">Int64</span>, <span class="CodeFragment">UInt64</span>, <span class="CodeFragment">Decimal</span>, <span class="CodeFragment">Single</span>, and <span class="CodeFragment">Double</span>.

</td>

</tr>

<tr style="mso-yfti-irow:15">

<td width="108" valign="top" style="width:81.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

<span class="CodeFragment">x % y</span>

<span class="CodeFragment">x mod y</span>

</td>

<td width="354" valign="top" style="width:265.5pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

Remainder. Supported types are <span class="CodeFragment">Int32</span>, <span class="CodeFragment">UInt32</span>, <span class="CodeFragment">Int64</span>, <span class="CodeFragment">UInt64</span>, <span class="CodeFragment">Decimal</span>, <span class="CodeFragment">Single</span>, and <span class="CodeFragment">Double</span>.

</td>

</tr>

<tr style="mso-yfti-irow:16">

<td width="103" rowspan="3" valign="top" style="width:77.4pt;border:solid black 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt">

Additive

</td>

<td width="108" valign="top" style="width:81.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

<span class="CodeFragment">x + y</span>

</td>

<td width="354" valign="top" style="width:265.5pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

Addition or string concatenation. Performs string concatenation if either operand is of type <span class="CodeFragment">String</span>. Otherwise, performs addition for the supported types <span class="CodeFragment">Int32</span>, <span class="CodeFragment">UInt32</span>, <span class="CodeFragment">Int64</span>, <span class="CodeFragment">UInt64</span>, <span class="CodeFragment">Decimal</span>, <span class="CodeFragment">Single</span>, <span class="CodeFragment">Double</span>, <span class="SpellE"><span class="CodeFragment">DateTime</span></span>, and <span class="SpellE"><span class="CodeFragment">TimeSpan</span></span>.

</td>

</tr>

<tr style="mso-yfti-irow:17">

<td width="108" valign="top" style="width:81.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

<span class="CodeFragment">x – y</span>

</td>

<td width="354" valign="top" style="width:265.5pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

Subtraction. Supported types are <span class="CodeFragment">Int32</span>, <span class="CodeFragment">UInt32</span>, <span class="CodeFragment">Int64</span>, <span class="CodeFragment">UInt64</span>, <span class="GramE"><span class="CodeFragment">Decimal</span></span>, <span class="CodeFragment">Single</span>, <span class="CodeFragment">Double</span>, <span class="SpellE"><span class="CodeFragment">DateTime</span></span>, and <span class="SpellE"><span class="CodeFragment">TimeSpan</span></span>.

</td>

</tr>

<tr style="mso-yfti-irow:18">

<td width="108" valign="top" style="width:81.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

<span class="CodeFragment">x & y</span>

</td>

<td width="354" valign="top" style="width:265.5pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

String concatenation. Operands may be of any type.

</td>

</tr>

<tr style="mso-yfti-irow:19">

<td width="103" rowspan="6" valign="top" style="width:77.4pt;border:solid black 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt">

Relational

</td>

<td width="108" valign="top" style="width:81.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

<span class="CodeFragment">x = y</span>

<span class="CodeFragment">x == y</span>

</td>

<td width="354" valign="top" style="width:265.5pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

Equal. Supported for reference types and the [primitive types](#_Predefined_types). Assignment is not supported.

</td>

</tr>

<tr style="mso-yfti-irow:20">

<td width="108" valign="top" style="width:81.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

<span class="CodeFragment">x != y</span>

<span class="CodeFragment">x <> y</span>

</td>

<td width="354" valign="top" style="width:265.5pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

Not equal. Supported for reference types and the [primitive types](#_Predefined_types).

</td>

</tr>

<tr style="mso-yfti-irow:21">

<td width="108" valign="top" style="width:81.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

<span class="CodeFragment">x < y</span>

</td>

<td width="354" valign="top" style="width:265.5pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

Less than. Supported for all [primitive types](#_Predefined_types) except <span class="CodeFragment">Boolean</span>, <span class="CodeFragment">Object</span> and <span class="SpellE"><span class="CodeFragment">Guid</span></span>.

</td>

</tr>

<tr style="mso-yfti-irow:22">

<td width="108" valign="top" style="width:81.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

<span class="CodeFragment">x > y</span>

</td>

<td width="354" valign="top" style="width:265.5pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

Greater than. Supported for all [primitive types](#_Predefined_types) except <span class="CodeFragment">Boolean</span>, <span class="CodeFragment">Object</span> and <span class="SpellE"><span class="CodeFragment">Guid</span></span>.

</td>

</tr>

<tr style="mso-yfti-irow:23">

<td width="108" valign="top" style="width:81.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

<span class="CodeFragment">x <= y</span>

</td>

<td width="354" valign="top" style="width:265.5pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

Less than or equal. Supported for all [primitive types](#_Predefined_types) except <span class="CodeFragment">Boolean</span>, <span class="CodeFragment">Object</span> and <span class="SpellE"><span class="CodeFragment">Guid</span></span>.

</td>

</tr>

<tr style="mso-yfti-irow:24">

<td width="108" valign="top" style="width:81.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

<span class="CodeFragment">x >= y</span>

</td>

<td width="354" valign="top" style="width:265.5pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

Greater than or equal. Supported for all [primitive types](#_Predefined_types) except <span class="CodeFragment">Boolean</span>, <span class="CodeFragment">Object</span> and <span class="SpellE"><span class="CodeFragment">Guid</span></span>.

</td>

</tr>

<tr style="mso-yfti-irow:25">

<td width="103" valign="top" style="width:77.4pt;border:solid black 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt">

Logical AND

</td>

<td width="108" valign="top" style="width:81.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

<span class="CodeFragment">x && y</span>

<span class="CodeFragment">x and y</span>

</td>

<td width="354" valign="top" style="width:265.5pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

Logical AND. Operands must be <span class="GramE">of</span> type <span class="CodeFragment">Boolean</span>.

</td>

</tr>

<tr style="mso-yfti-irow:26">

<td width="103" valign="top" style="width:77.4pt;border:solid black 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt">

Logical OR

</td>

<td width="108" valign="top" style="width:81.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

<span class="CodeFragment">x || y</span>

<span class="CodeFragment">x or y</span>

</td>

<td width="354" valign="top" style="width:265.5pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

Logical OR. Operands must be <span class="GramE">of</span> type <span class="CodeFragment">Boolean</span>.

</td>

</tr>

<tr style="mso-yfti-irow:27;mso-yfti-lastrow:yes">

<td width="103" valign="top" style="width:77.4pt;border:solid black 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt">

Conditional

</td>

<td width="108" valign="top" style="width:81.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

<span class="GramE"><span class="CodeFragment">x ?</span></span> <span class="CodeFragment">y : z</span>

</td>

<td width="354" valign="top" style="width:265.5pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0in 5.4pt 0in 5.4pt">

Evaluates <span class="CodeFragment">y</span> if <span class="CodeFragment">x</span> is true, evaluates <span class="CodeFragment">z</span> if <span class="CodeFragment">x</span> is false.

</td>

</tr>

</tbody>

</table>

## <a name="_Anonymous_Object_Creation"></a><a name="_Constructor_and_Method"></a><span style="mso-fareast-font-family:&quot;Times New Roman&quot;">Method and Constructor Invocations</span>

The expression language limits invocation of methods and constructors to those declared public in the [accessible types](#_Predefined_types). This restriction exists to protect against unintended side effects from invocation of arbitrary methods.

The expression language permits getting (but not setting) the value of any reachable public field, property, or indexer.

Overload resolution for methods, constructors, and indexers uses rules similar to C#. In informal terms, overload resolution will pick the best matching method, constructor, or indexer, or report an ambiguity error if no single best match can be identified.

Note that constructor invocations are not prefixed by <span class="CodeFragment">new</span>. The following example creates a <span class="SpellE"><span class="CodeFragment">DateTime</span></span> instance for a <span class="SpellE">specfic</span> year, month, and day using a constructor invocation:

<span class="SpellE"><span class="GramE">orders.Where</span></span><span class="GramE">(</span><span style="color:#A31515">"<span class="SpellE">OrderDate</span> >= <span class="SpellE">DateTime</span>(2007, 1, 1)"</span>);

## <a name="_Anonymous_Object_Initializer"></a><a name="_Data_Object_Initializer"></a><span style="mso-fareast-font-family:&quot;Times New Roman&quot;">Data Object Initializers</span>

A data object <span class="SpellE">initializer</span> creates a [data class](#_Dynamic_Data_Classes) and returns an instance of that class. The properties of the data class are inferred from the data object <span class="SpellE">initializer</span>. Specifically, a data object <span class="SpellE">initializer</span> of the form

<span class="GramE">new(</span>e1 as p1, e2 as p2, e3 as p3)

<span class="GramE">creates</span> a data class with three properties, <span class="CodeFragment">p1</span>, <span class="CodeFragment">p2</span>, and <span class="CodeFragment">p3</span>, the types of which are inferred from the expressions <span class="CodeFragment">e1</span>, <span class="CodeFragment">e2</span>, and <span class="CodeFragment">e3</span>, and returns an instance of that data class with the properties initialized to the values computed by <span class="CodeFragment">e1</span>, <span class="CodeFragment">e2</span>, and <span class="CodeFragment">e3</span>. A property <span class="SpellE">initializer</span> may omit the <span class="CodeFragment">as</span> keyword and the property name provided the associated expression is a field or property access. The example

<span class="SpellE"><span class="GramE">customers.Select</span></span><span class="GramE">(</span><span style="color:#A31515">"new(<span class="SpellE">CompanyName</span> as Name, Phone)"</span>);

<span class="GramE">creates</span> a data class with two properties, <span class="CodeFragment">Name</span> and <span class="CodeFragment">Phone</span>, and returns a sequence of instances of that data class initialized from the <span class="SpellE"><span class="CodeFragment">CompanyName</span></span> and <span class="CodeFragment">Phone</span> properties of each customer.

## <a name="_Current_Instance"></a><span style="mso-fareast-font-family:&quot;Times New Roman&quot;">Current Instance</span>

When parsing a lambda expression with a single unnamed parameter, the members of the unnamed parameter are automatically in scope in the expression string, and the [_<span style="font-family:&quot;Calibri&quot;,&quot;sans-serif&quot;;color:windowtext;text-decoration:
none;text-underline:none">current instance</span>_](#_Current_Instance) given by the unnamed parameter can be referenced in whole using the keyword <span class="CodeFragment">it</span>. For example,

<span class="SpellE"><span class="GramE">customers.Where</span></span><span class="GramE">(</span><span style="color:#A31515">"Country = @0"</span>, country);

<span class="GramE">is</span> equivalent to

<span class="SpellE"><span class="GramE">customers.Where</span></span><span class="GramE">(</span><span style="color:#A31515">"<span class="SpellE">it.Country</span> = @0"</span>, country);

The [IQueryable extension methods](#_IQueryable_Extension_Methods) all parse their expression arguments as lambda expressions with a single unnamed parameter.

## <a name="_Dynamic_Expression_Invocation"></a><span style="mso-fareast-font-family:
&quot;Times New Roman&quot;">Dynamic Lambda Invocation</span>

An expression can reference other dynamic lambda expressions through _<span style="font-family:&quot;Calibri&quot;,&quot;sans-serif&quot;">dynamic lambda invocations</span>_. A dynamic lambda invocation consists of a substitution variable identifier that references an instance of <span class="SpellE"><span class="CodeFragment">System.Linq.Expressions.LambdaExpression</span></span>, followed by an argument list. The arguments supplied must be compatible with the parameter list of the given dynamic lambda expression.

The following parses two separate dynamic lambda expressions and then combines them in a predicate expression through dynamic lambda invocations:

<span style="color:#2B91AF">Expression</span><<span class="SpellE"><span style="color:#2B91AF">Func</span></span><<span style="color:#2B91AF">Customer</span>, <span class="SpellE"><span style="color:blue">bool</span></span>>> e1 =  
    <span class="SpellE"><span style="color:#2B91AF">DynamicExpression</span>.ParseLambda</span><<span style="color:#2B91AF">Customer</span>, <span class="SpellE"><span style="color:blue">bool</span></span><span class="GramE">>(</span><span style="color:#A31515">"City = \"London\""</span>);  
<span style="color:#2B91AF">Expression</span><<span class="SpellE"><span style="color:#2B91AF">Func</span></span><<span style="color:#2B91AF">Customer</span>, <span class="SpellE"><span style="color:blue">bool</span></span>>> e2 =  
    <span class="SpellE"><span style="color:#2B91AF">DynamicExpression</span>.ParseLambda</span><<span style="color:#2B91AF">Customer</span>, <span class="SpellE"><span style="color:blue">bool</span></span>>(<span style="color:#A31515">"<span class="SpellE">Orders.Count</span> >= 10"</span>);  
<span style="color:#2B91AF">IQueryable</span><<span style="color:#2B91AF">Customer</span>> query =  
    <span class="SpellE">db.Customers.Where</span>(<span style="color:#A31515">"@0(it) and @1(it)"</span>, e1, e2);

It is of course possible to combine static and dynamic lambda expressions in this fashion:

<span style="color:#2B91AF">Expression</span><<span class="SpellE"><span style="color:#2B91AF">Func</span></span><<span style="color:#2B91AF">Customer</span>, <span class="SpellE"><span style="color:blue">bool</span></span>>> e1 =  
    c => <span class="SpellE">c.City</span> == <span style="color:#A31515">"London"</span><span class="GramE">;</span>  
<span style="color:#2B91AF">Expression</span><<span class="SpellE"><span style="color:#2B91AF">Func</span></span><<span style="color:#2B91AF">Customer</span>, <span class="SpellE"><span style="color:blue">bool</span></span>>> e2 =  
    <span class="SpellE"><span style="color:#2B91AF">DynamicExpression</span>.ParseLambda</span><<span style="color:#2B91AF">Customer</span>, <span class="SpellE"><span style="color:blue">bool</span></span>>(<span style="color:#A31515">"<span class="SpellE">Orders.Count</span> >= 10"</span>);  
<span style="color:#2B91AF">IQueryable</span><<span style="color:#2B91AF">Customer</span>> query =  
    <span class="SpellE">db.Customers.Where</span>(<span style="color:#A31515">"@0(it) and @1(it)"</span>, e1, e2);

The examples above both have the same effect as:

<span style="color:#2B91AF">IQueryable</span><<span style="color:#2B91AF">Customer</span>> query =  
    <span class="SpellE">db.Customers.Where</span>(c => <span class="SpellE">c.City</span> == <span style="color:#A31515">"London"</span> && <span class="SpellE">c.Orders.Count</span> >= 10)<span class="GramE">;<span style="display:none;mso-hide:all">n</span></span> <span style="display:none;
mso-hide:all">a predicate expression c lambda expressions and then combines them through dynamic lambda invocations</span>

## <span class="GramE"><span style="mso-fareast-font-family:&quot;Times New Roman&quot;;
display:none;mso-hide:all">combines</span></span> <span style="mso-fareast-font-family:
&quot;Times New Roman&quot;;display:none;mso-hide:all">two <span class="SpellE">seperately</span> parsed lambda expressions in a single <span class="SpellE">predicate:e</span> dynamic lambda expression. <span class="SpellE">System.Linq.Expressions.Lam<span style="mso-hide:none">Sequence</span></span></span> <span style="mso-fareast-font-family:
&quot;Times New Roman&quot;">operators</span>

A subset of the Standard Query Operators is supported for objects that implement <span class="SpellE"><span class="CodeFragment">IEnumerable</span></span><span class="CodeFragment"><T></span>. Specifically, the following constructs are permitted, where <span class="SpellE">_seq_</span> is an <span class="SpellE"><span class="CodeFragment">IEnumerable</span></span><span class="CodeFragment"><T></span> instance, _predicate_ is a <span class="SpellE"><span class="GramE">boolean</span></span> expression, and _selector_ is an expression of any type:

<span class="SpellE"><span class="GramE">_<span style="font-family:&quot;Calibri&quot;,&quot;sans-serif&quot;">seq</span>_</span></span> <span class="GramE"><span class="CodeFragment">.</span></span> <span class="CodeFragment">Where</span> <span class="GramE"><span class="CodeFragment">(</span> _<span style="font-family:
&quot;Calibri&quot;,&quot;sans-serif&quot;">predicate</span>_</span> <span class="CodeFragment">)</span>                            <span class="SpellE">_<span style="font-family:&quot;Calibri&quot;,&quot;sans-serif&quot;">seq</span>_</span> <span class="CodeFragment">.</span> <span class="CodeFragment">Any</span> <span class="CodeFragment">(</span> <span class="CodeFragment">)</span>

<span class="SpellE"><span class="GramE">_<span style="font-family:&quot;Calibri&quot;,&quot;sans-serif&quot;">seq</span>_</span></span> <span class="GramE"><span class="CodeFragment">.</span></span> <span class="CodeFragment">Any</span> <span class="GramE"><span class="CodeFragment">(</span> _<span style="font-family:
&quot;Calibri&quot;,&quot;sans-serif&quot;">predicate</span>_</span> <span class="CodeFragment">)</span>                                 <span class="SpellE">_<span style="font-family:&quot;Calibri&quot;,&quot;sans-serif&quot;">seq</span>_</span> <span class="CodeFragment">.</span> <span class="CodeFragment">All</span> <span class="GramE"><span class="CodeFragment">(</span> _<span style="font-family:
&quot;Calibri&quot;,&quot;sans-serif&quot;">predicate</span>_</span> )

<span class="SpellE"><span class="GramE">_<span style="font-family:&quot;Calibri&quot;,&quot;sans-serif&quot;">seq</span>_</span></span> <span class="GramE"><span class="CodeFragment">.</span></span> <span class="CodeFragment">Count</span> <span class="CodeFragment">(</span> <span class="CodeFragment">)</span>                                                <span class="SpellE"><span class="GramE">_<span style="font-family:&quot;Calibri&quot;,&quot;sans-serif&quot;">seq</span>_</span></span> <span class="GramE"><span class="CodeFragment">.</span></span> <span class="CodeFragment">Count</span> <span class="GramE"><span class="CodeFragment">(</span> _<span style="font-family:
&quot;Calibri&quot;,&quot;sans-serif&quot;">predicate</span>_</span> <span class="CodeFragment">)</span>

<span class="SpellE"><span class="GramE">_<span style="font-family:&quot;Calibri&quot;,&quot;sans-serif&quot;">seq</span>_</span></span> <span class="GramE"><span class="CodeFragment">.</span></span> <span class="CodeFragment">Min</span> <span class="GramE"><span class="CodeFragment">(</span> _<span style="font-family:
&quot;Calibri&quot;,&quot;sans-serif&quot;">selector</span>_</span> <span class="CodeFragment">)</span>                                    <span class="SpellE">_<span style="font-family:&quot;Calibri&quot;,&quot;sans-serif&quot;">seq</span>_</span> <span class="CodeFragment">.</span> <span class="CodeFragment">Max</span> <span class="GramE"><span class="CodeFragment">(</span> _<span style="font-family:
&quot;Calibri&quot;,&quot;sans-serif&quot;">selector</span>_</span> <span class="CodeFragment">)</span>

<span class="SpellE"><span class="GramE">_<span style="font-family:&quot;Calibri&quot;,&quot;sans-serif&quot;">seq</span>_</span></span> <span class="GramE"><span class="CodeFragment">.</span></span> <span class="CodeFragment">Sum</span> <span class="GramE"><span class="CodeFragment">(</span> _<span style="font-family:
&quot;Calibri&quot;,&quot;sans-serif&quot;">selector</span>_</span> <span class="CodeFragment">)</span>                                    <span class="SpellE">_<span style="font-family:&quot;Calibri&quot;,&quot;sans-serif&quot;">seq</span>_</span> <span class="CodeFragment">.</span> <span class="CodeFragment">Average</span> <span class="GramE"><span class="CodeFragment">(</span> _<span style="font-family:
&quot;Calibri&quot;,&quot;sans-serif&quot;">selector</span>_</span> <span class="CodeFragment">)</span>

In the _predicate_ and _selector_ expressions, the members of the [current instance](#_Current_Instance) for that sequence operator are automatically in scope, and the instance itself can be referenced using the keyword <span class="CodeFragment">it</span>. An example:

<span class="SpellE"><span class="GramE">customers.Where</span></span><span class="GramE">(</span><span style="color:#A31515">"<span class="SpellE">Orders.Any</span>(Total >= 1000)"</span>);

## <span class="SpellE"><span style="mso-fareast-font-family:&quot;Times New Roman&quot;">Enum</span></span> <span style="mso-fareast-font-family:&quot;Times New Roman&quot;">type support</span>

The expression language supports an [implicit conversion](#_Conversions_1) from a string literal to an <span class="SpellE">enum</span> type provided the string literal contains the name of a member of that <span class="SpellE">enum</span> type. For example,

<span class="SpellE"><span class="GramE">orders.Where</span></span><span class="GramE">(</span><span style="color:#A31515">"<span class="SpellE">OrderDate.DayOfWeek</span> = \"Monday\""</span>);

<span class="GramE">is</span> equivalent to

<span class="SpellE"><span class="GramE">orders.Where</span></span><span class="GramE">(</span><span style="color:#A31515">"<span class="SpellE">OrderDate.DayOfWeek</span> = @0"</span>, <span class="SpellE"><span style="color:#2B91AF">DayOfWeek</span>.Monday</span>);

</div>