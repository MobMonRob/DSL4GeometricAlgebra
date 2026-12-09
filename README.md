# DSL4GA
This repository contains code to work with multivector expressions of geometric algebra. The idea is to realise a complete toolchain with a geometric algebra specific domain specific language based on [Truffle/Graal](https://www.graalvm.org/latest/graalvm-as-a-platform/language-implementation-framework/) with state of the art smart editing features, debugging functionality and a fast implementation based on [JCasADi](https://github.com/MobMonRob/JCasADi/) focused on bringing algorithmic differentation in the world of geometric algebra.


## Disclaimer
The current state of the project is more than a proof of concept but it is not advised to use it in real world applications. There are too less experiences with bigger programs and applications. If you have feedback or feature suggestions, please create a new GitHub Issue.

Especially be cautious regarding:
- The documentation may not be up to date.
- Breaking changes can occur at any time.
- There is still no static type system. Even trivial errors may only be noticed late while executing. Sometimes exceptions are raised later than the actual error or not at all. Thus erroneous code can lead to undefined behaviour.
- Rules specified in the documentation may not be consistently enforced with an eager exception. But adherence to them will avoid undefined behaviour and increase intelligibility of raised exceptions.


## Features Overview
- Domain specific language ("DSL") for Geometric Algebras. Including user defined functions.
- Multiple Geometric Algebras can be used (Currently CGA and PGA). New ones can be added fast with changes in GACasADi.
- Debugging to step through the DSL code and view variables content. Enabled by GraalVM. Tested with Netbeans.
- Visualization of objects while debugging.
- Fast numeric evaluation due to the internal use of sparsity and symbolic simplification of expressions (with CasADi and Maxima CAS). Additionally, the use of Geometric Algebra linearizes some transformations which increases likelyhood that the CAS finds shorter (faster) expressions.
- LaTeX printing of expressions (with help of Maxima). Currently only at the end of program execution. Adding more flexibility is planned.
- Export of optimized plain C-code (no dependency to any further library)


## GraalVM Setup
Download [GraalVM (23.1.2) for JDK 21 Community 21.0.2](https://github.com/graalvm/graalvm-ce-builds/releases/tag/jdk-21.0.2) (Linux (amd64), Java21).

Extract the downloaded archive to an arbitrary location.


### Netbeans configuration
Add a new java platform with the name "GraalVM". \
If you use Netbeans IDE with newer version than 21 you have to start the IDE with JDK 21 to be able to build because the build configuration is configured to use the default JDK which is the JDK the IDE is started or you can configure explicit the platform to build by following steps and further the project configuration steps:\
- open project properties via right-click on the project
- navigate to Build / Compile
- click "Manage Java Platforms..."

or navigate to this point via the Tools main menu.

- click "Add Platform..."
- In the poping-up wizard:
  - select platform type "Java Standard Edition"
  - choose the platform folder within the extracted archive.
  - name it "GraalVM"


### Netbeans project configuration
- open project properties via right-click on the project
- navigate to Build / Compile
- in the drop-down list labeled "Java Platform" choose "GraalVM"


## GraalVM Update
Redo the [GraalVM Setup](#graalvm-setup) with the new version. If you use same path and foldername as before, you can skip the step [Netbeans configuration](#netbeans-configuration).

If you are the first collaborator updating to a new version, you also need to
- update the download link [in this documentation](#graalvm-setup).
- update the `graalvm.version` property in the [pom.xml of the DSL4GA__Parent](pom.xml). Note, that it differs from the JDK Version. "Language runtimes" is the keyword for it in the text of the download page.
- try building the project and fix broken code.


## Dependencies Setup
The project depends on the vecmath library in the refactored version of the JogAmp Community. Your can find this library [here](https://jogamp.org/deployment/java3d/1.7.1-build-20200222/vecmath.jar). Unfortunately there is no maven repository available. That is why you need to download the jar file manually and add it as a local depency of the project. To do this in the nebeans ide: Right-click on the depencies of the project and add the dependency manually. The group id is "org.jogamp.java3d", the artifactId is "vecmath" and the type is "jar". \
Alternatively clone it from [GitHub](https://github.com/JogAmp/vecmath/tree/dev1.7.1), update the compiler version in it's pom.xml and build it.

Clone and checkout
- [SparseMatrix](https://github.com/orat/SparseMatrix)
- [GeometricAlgebra](https://github.com/orat/GeometricAlgebra) - DEPRECATED
- [ConformalGeometricAlgebra](https://github.com/orat/ConformalGeometricAlgebra) - DEPRECATED
- [JNativeLibLoader](https://github.com/MobMonRob/JNativeLibLoader)
- [JCasADi](https://github.com/MobMonRob/JCasADi)
- [GACalcAPI](https://github.com/orat/GACalcAPI)
- [GACasADi](https://github.com/orat/GACasADi)
- [Euclid3DViewAPI](https://github.com/orat/Euclid3DViewAPI) - API to external visualization tools
- [EuclidView3d](https://github.com/orat/EuclidView3d) - default visualization tool which opens its own frame (optional, if not included no default visualization is available)
- (Optional) [netbeans-ocga](https://github.com/orat/netbeans-ocga) - Netbeans Plugin for syntax highlighting, etc.

and build the projects in these repositories to have them available in your local Maven cache. Some of them require a C++ compiler and Linux to build. Read the README.md of these projects to make sure the projects will build. Once build, the artifacts should run on Windows as well.

SparseMatrix is a simple Java sparse matrix implementation used primarily as interface between the annotation based Java API and the DSL. So it allows to write code independend from GA-specific objects. GACasADi is a fast symbolic implementation of GA based on [CasADI](https://web.casadi.org/). A Java-Wrapper for CasADI based on [Swig](https://www.swig.org/) is used for Java integration.

Install Maxima 5.47.0 on your system.


## Run
In order to run the example invokation [`App`](DSL4GA_Impl_Truffle/src/main/java/de/dhbw/rahmlab/dsl4ga/impl/truffle/App.java) make sure you successfully executed the steps [GraalVM Setup](#graalvm-setup) and [Dependencies Setup](#dependencies-setup) beforehand. \
If you use an IDE other than Netbeans and execute the generated .class files directly rather than the generated .jar file, it might be necessary to configure the Maven execution in your IDE with the same properties set in the [`nbactions.xml`](nbactions.xml) file.

Generally, to run a `.ocga`-file, you have to
- Create a [`TruffleProgramFactory`](DSL4GA_Impl_Truffle/src/main/java/de/dhbw/rahmlab/dsl4ga/impl/truffle/api/TruffleProgramFactory.java) while passing the correct reference to your file.
- Invoke the returned [`TruffleProgram`](DSL4GA_Impl_Truffle/src/main/java/de/dhbw/rahmlab/dsl4ga/impl/truffle/api/TruffleProgram.java) with values of the correct shape.

**Only scalars can be passed to and received from the main function.**

**The user is responsible to include the correct up- and down-projections between the external scalar values and the multivectors of their chosen algebra into their `.ga`-file.**


## Annotation based API
An [annotation based API](DSL4GA_Annotation/README.md) useful especially for testing is available.

## Netbeans IDE Tooling

### Syntax-Highlighting
A Syntax-Highlighting plugin for the Netbeans-IDE can be found [here](https://github.com/orat/netbeans-ocga/tree/master).

### Insertion of special characters
A Netbeans-IDE plugin which adds a submenu into the context-menu of the editor to insert CGA-specific symbols and operators can be found [here](https://github.com/orat/netbeans-cgasymbols).

### Visualization
Default is to show visualizations in a seperate window. But the the module DSL4GAViewer it is possible to connect to Visualizer window which is integrated into netbeans. To use this functionality the netbeans-IDE must run the netbeans-EudlcidView3d plugin.

## Implementations
There are two implementations of the [API](DSL4GA_API):
- [Truffle](DSL4GA_Impl_Truffle), which will be optimized for a good development experience. **Use truffle by default.**
- [Fast](DSL4GA_Impl_Fast), which will be optimized for runtime -not parsing- performance.

Both implementations share that their initialization is time-consuming, but repeated invocations are executed fast. \
Their syntax will be the same in the longrun. However, some features will never be implemented in Fast. These are: visualization, debugger. \
Fast will be used to measure the runtime difference to Truffle if certain CasADi features are used which are incompatible with a smooth debugging experience.

**Fast is currently broken. Do not use it!**
- Recent changes in the grammar are not handled properly.
- Builtins and operators can be missing or wrong.
- Missing features: arrays, higher-order functions.

## Syntax

### Algebra definitions
The first line needs to declare the algebra used. Optionally, the implementation can be specified, too. \
With algebra being "cga" and implementation being "theImpl", the first line would be:
```
#algebra cga theImpl
```

At the moment only the algebras "cga" and "pga" are available.

### Function definitions
#### Rules
- There needs to be at least one function defined with the name `main`. Invokations of the program will call this one first.
- Currently, callees need to be defined above the callers.
- Recursion is not possible.
- In consequence, `main` needs to be the last function defined.
- Function overloading is currently not supported and will lead to an exception.
- A function will return only the list in the last line of its definition.
- The return value of a call needs to be assigned to a variable.
- An assignment to multiple variables in the same line is possible if the right side consists only of a call.
- The count of the assigned variables must match the count of the result values of a call.
- With an assignment to "_", a return value can be discarded. This is only possible for calls which return at least two values.
- If the right side of an assignment is not only a call but a composed expression, within it are only calls allowed which return exactly one value.
- Variable mutation is not possible. This means, that once assigned, its value cannot change until it scope ends. But if the same scope is entered multiple times, each time the variable can have a different value.
- Functions are pure. This means they 1. are right-unique relations from their arguments to their returns und 2. have no side effects. Thus these "function" subroutines behave similar to mathematical functions.


#### Example
Custom functions can be defined like in the following example:
```
fn test(a) {
	a, 5
}

fn main(a, b) {
	_, c = test(b)
	a, b, c
}
```

### Arrays
```
// Parameter
fn callee(a[]) {
	// Return
	a, a
}

fn caller() {
	// Init
	a[] = {0, 1, 2, 3}

	// Argument
	// Multiple assignment
	b[], c[] = callee(a)

	// Slicing
	/// First index: Start inclusive
	/// Second index: End exclusive
	/// -1: last index of array
	d[] = a[1:-2] // {1}
	e[] = a[1:] // {1, 2, 3}

	// Access
	f = a[0] // 0
	g = a[-1] // 3

	// Reversal
	h[] = reversed(a) // {3, 2, 1, 0}

	// Concatenation of 2 arrays
	i[] = concat(a, a) // {0, 1, 2, 3, 0, 1, 2, 3}

	// Range
	//// Start inclusive
	//// Stop exclusive
	//// Step
	j[] = range(1, 10, 1)
}
```

#### Rules
- Arrays are static. Their size cannot change.
- The main Function shall not receive or return arrays.

### Higher-order functions “HOF”
HOF are currently primarily used to express iteration. \
HOF currently cannot be defined in the language itself. Instead HOF builtins are provided.

#### Available HOF builtins
| HOF         | Explanation |
| :---------- | :---------- |
| map         | Execute its argument function and return all intermediate result values. Evaluates independent inputs entirely in parallel or sequentially. No state transfers between evaluations. Parallelisation support for Threads, OpenMP, OpenCL and Serial.|
| mapaccum    | Same as map, but accumulate on the first argument and result value of its argument function. Evaluates sequentially while passing an accumulator (state) forward to the next step. No Parallelisation support (Inherently sequential due to state dependency). Reduces creation time, saves memory and therefore allows to work with 2 order bigger problems.|
| mapfold     | Same as mapaccum, but return only the last result values. Evaluates sequentially like mapaccum, but accumulates into a single reduction space (e.g., a cumulative sum). No Parallelisation support (Inherently sequential).|

The high order functions map, mapaccum, and mapfold are structural loop constructs designed to automate the evaluation of an existing Function object over multiple inputs. Instead of constructing large symbolic loops in Python or MATLAB (which creates a massive, memory-heavy expression graph and drastically slows down execution), these constructs embed loop logic directly into the C++ core graph of CasADi.

#### Pseudocode signatures
- `map(Func<SimpleX... -> SimpleY...>, Array/Simple...) -> Tuple of Array of Simple`
- `mapaccum(Func<SimpleAcc, SimpleCurrent... -> SimpleAcc, SimpleOut...>, SimpleAccInit, Array/Simple...) -> Tuple of Array of Simple, Tuple of Array of Simple`
- `mapfold(Func<SimpleAcc, SimpleCurrent... -> SimpleAcc, SimpleOut...>, SimpleAccInit, Array/Simple...) -> Tuple`

#### Rules
- The first argument of the HOF builtins is always a function “the argument function”.
- The argument function does not receive or return arrays.
- All the array arguments need to have the same size, that is the count of the elements of the respective array.
- The iteration count is equal to the size of all the arguments arrays.
- Simple value (not array) arguments will be repeated for each iteration.
- The HOF calls its argument function in each iteration with the array elements at the index equal to the iteration.
- mapaccum and mapfold only: each iteration depends on the previous iteration. To achieve this, a single accumulator variable is used. It has to be the first argument and the first return value of the argument function. The first value of the accumulator variable is the second argument of the respective HOF.

#### Optimization modes of map
- **serial**: Evaluates inputs sequentially in C++.
- **unroll**: Unrolls the loop into standard scalar graphs (reverts optimization; useful only for tiny dimensions).
- **thread**: Spawns a pool of native OS threads across system CPU cores. Pros: Memory is shared efficiently. Best use case: Medium-scale optimization problems (e.g., N = 50 to 500) with a moderate number of states. Excellent for multi-core desktop CPUs.
- **openmp**: Deploys tasks to multi-core CPUs, GPUs, or FPGAs for massive parallelization (highly effective for image processing or particle evaluations). Multi-threading managed via compiler directives (#pragma omp parallel for). Pros: Extremely low scheduling overhead compared to raw std::thread. It utilizes highly optimized work-stealing thread pools provided by the compiler (GCC/Clang). Cons: Requires CasADi to be explicitly compiled with OpenMP support (default in most binaries, but occasionally missing in custom builds). Best use case: High-performance computing (HPC) nodes or heavy multiple-shooting formulations where thread scheduling overhead matters.
- **opencl**: CasADi translates the symbolic expressions of the base function directly into OpenCL kernel C code, compiles it on the fly, and loads it onto a GPU or accelerator. Pros: Can evaluate thousands (N > 10,000) of function instances simultaneously. Cons: High initial compilation latency when the script starts. Only works if your base function consists entirely of operations supported by CasADi's OpenCL code-generator (complex conditional logic or custom C-plugins inside the base function will fail). Best use case: Large Monte Carlo simulations, particle filters, or massive parallel parameter estimation sweeps.

#### Remarks
Compilation for Codegen: For maximum speed, you can export the mapped function to C code using f_parallel.generate() and compile it using gcc -O3 -fopenmp. Loading the compiled .so or .dll back into CasADi eliminates virtual machine overhead entirely.

#### Examples
```
fn add(a, b) {
	a+b, a
}

fn main() {
	a[] = {0, 1, 2}

	b[], c[] = map(add, 1, a)
	// b[] = {1, 2, 3}
	// c[] = {1, 1, 1}

	d[], e[] = mapaccum(add, 1, a)
	// d[] = {1, 2, 4}
	// e[] = {1, 1, 2}

	f, g = mapfold(add, 1, a)
	// f = 4
	// g = 2
}
```

### Visualization
Variables can be visualized after assignment with one or two preceding colons.
- `:a` will assume **extrinsic** (IPNS for CGA, CPNS for PGA) representation.
- `::a` will assume **intrinsic** (OPNS for CGA and PGA) representation.

After leaving a function, the visualizations done in it will be cleaned up. Visualizations from the calling function remain.

Example visualization syntax within context:
```
fn main(a, b) {
	:c = a
	::d = b
}
```

The color of the visualized objects depends on the grade of the geometric object.
| grade | color |
| ------| ----- |
|   1   | red   |
|   2   | green |
|   3   | blue  |
|   4   | yellow|

### Expressions
- Numeric literals like "0.5" and scalar constants like "π" are in OPNS representation.

### Operators
Hint: Operator precedence determines how operators are parsed concerning each other. A higher precedence number
results in a higher binding strength. Thus operators with higher precedence become the operands of operators with lower precedence.

Exceptions from the precedence rules:
- Expressions like `a-b` evaluate to `subtraction(a, b)` instead of `geometric_product(a, negate(b))`.

#### 2-ary operators
All 2-ary operators are left-associative.

##### Base 2-ary operators
Hint: The Unicode and Latex name for the symbol used for left contraction is "RIGHT FLOOR" and for right contraction is "LEFT FLOOR". Please be cautious to this detail when writing Latex or programming tools which work with the language.

| precedence | symbol   | latex   | unicode | name | hints |
| :--------: | :------: | ------- | ------- | ---- | ----- |
| 4          |          |         | \u0020  | geometric product | Zero or more space characters are interpreted as the operator. |
| 3          | &#x2227; | \wedge  | \u2227  | "wedge" or outer product (join/union or meet/intersection dependendend of the orientation type of the arguments) |
| 1          | &#x002B; | +       | \u002B  | addition | |
| 1          | &#x002D; | -       | \u002D  | subtraction | |
| 3          | &#x230B; | \rfloor | \u230B  | left contraction |  |
| 3          | &#x230A; | \lfloor | \u230A  | right contraction | | where the grade operator for negative grades is zero. This implies that `something of higher grade cannot be contracted onto something of lower grade`. |
| 3          | &#x2228; | \vee    | \u2228  | "vee" or regressive product (join/union or meet/intersection dependendend of the orientation type of the arguments) | |
| 2          | &#x002F; | /       | \u002F  | division (inverse geometric product) |  |

##### Implementation
$A\wedge B = \langle A B\rangle_{|k+l|}$

$A\rfloor B = \langle A B\rangle_{|l-k|}$

##### Additional 2-ary operators
| precedence | symbol   | latex | unicode | description |
| :--------: | :------: | ------| ------- | ----------- |
| 3			 | &#x00D7; | \times | \u00D7  | commutator product |
| 3          | &#x22C5; | \cdot  | \u22C5  | dot product (inner product without scalar parts) |
| 3          | &#x2229; | \cap   | \u2229  | meet (intersection) = largest common subspace |
| 3          | &#x222A; | \cup   | \u222A  | join  (union) of two subspaces is there smallest superspace = smallest space containing them both |
| 3          | &#x2299; | \odot  | \u2299  | hadamard product (element-wise multiplication) |

##### Implementation
$A\cdot B=\langle A B\rangle_{|k-l|,k\neq 0, l\neq 0}$

#### 1-ary operators
All 1-ary operators have higher precedence than 2-ary ones. \
All 1-ary operators are right-sides except from the negate operator '-'. \
Except dual/undual the operators cancel itself so if your write X&#732;&#732; no reverse is executed.

#### Base 1-ary operators
| precedence | symbol           | latex                         | unicode      | description |  CLUscript |
| :--------: | :--------------: | ----------------------------- | ------------ | ----------- |  :------- |
| 5          | &#x002D;         | &#x002D;                      | \u002D       | negate      |  - |
| 6          | &#x207B;&#x00B9; | \textsuperscript{-1}          | \u207B\u00B9 | general inverse |  |
| 6          | &#x002A;         | \textsuperscript{\*}          | \u002A       | Hodge dual (from intrinsic to extrinsic orient type)     | ! |
| 6          | &#x02DC;         | \textsuperscript{$\tilde$}    | \u02DC       | reverse/adjoint: reverse all multiplications (e.g. inverse for rotor) |  &#732; |
| 6          | &#x2020;         | \textsuperscript{\textdagger} | \u2020       | clifford conjugate (a sign change operation) | |

There exist three types of involution operations: Space inversion, reversion and the combination of both the clifford conjugation.

#### Additional 1-ary operators
| precedence | symbol           | latex                 | unicode      | description |
| :--------: | :--------------: | --------------------- | ------------ | ----------- |
| 6          | &#x207B;&#x002A; | \textsuperscript{-\*} | \u207B\u002A | Hoge undual (from extrinsic to intrinsic orientation type) |
| 6          | &#x00B2;         | \textsuperscript{2}                     | \u00B2       | square |
| 6          | &#x005E;         | \textsuperscript{$\wedge$}                      | \u005E       | grade involution/inversion (a sign change operation) $\hat{M} = \sum\limits_k{(-1)^k\langle M\rangle_{k}}$|

#### Composite operators
| symbol | latex | unicode      | description |
| :----------------------------------------------------------------------------------------------------------------: | ----- | ------------ | ----------- |
| &#x003C;multivector&#x003E;&#x209A; (with &#x209A; ∈ {&#x2080;, &#x2081;, &#x2082;, &#x2083;, &#x2084;, &#x2085;}) |       | &#x003C; = \u003C,  &#x003E; = \u003E, &#x2080; = \u2080, &#x2081; = \u2081, &#x2082; = \u2082, &#x2083; = \u2083, &#x2084; = \u2084, &#x2085; = \u2085| grade extraction, grade p=0-5 as subscript |

### Built-in functions
| symbol      | description |
| :---------- | ------------ |
| dot()       | dot product, 0-grade indcluded - different to inner product |
| ip()        | inner product, 0-grade is excluded different to the dot-product |
| scp()       | scalar product |
| up()        | up-projection of an euclidian point represented by an euclidean vector into the space of the multivector (with intrinsic orientation type) |
| down()      | down-projection of a multivector point with intrinsic orientation type into the euclidean space (by normalization and rejection from the minkowski plane E0 in the case of CGA) |
| exp()       | exponential of a bivector or a scalar |
| log()       | logarithm of general rotor/even multivector (should be normalized) |
| normalize() | normalize of an even multivector (general rotor, scalars inclusive)|
| sqrt()      | squared root of a general rotor/even multivector or a scalar |
| squaredNorm()      | squared norm of a mulitvector |

#### Functions to work with and manipulate coefficients of multivectors
| symbol      | description |
| :---------- | ------------ |
| setBlade()  | with 3 multivectors as arguments. 1. the multivector to be applied on, 2. the bladeIndexMV which contains only 1 blade, used to select the blade, 3. a scalar containing the expression or value the selected blade's coefficient will be set to. Can be used to enforce structural zeroes. |
| filterGrade() | Retains only blades of the given grade. 1. argument: mv to be filtered. 2. argument: grade. |
| idle()      | idle part of the multivector (Blades containing base elements with metric 0 or -1. (without 0-grade scalar)) - encodes the position relative to the origin; an object with a vanashing idea part necessarily passes through the origin |
| euclid()    | euclidean part of the multivector (Blades containing **only** base elements with metric 1 and no others. (without 0-grade scalar)) - encodes the objects orientation or weight; an object with a non zero euclidean part is called finite; an object with a vanashing euclidean part is called idle  |
| coef()      | with two multivectors as arguments. The second defines the blade and therefore must be a one blade multivector only. The function extracts the coefficient for this blade in the first argument as as scalar, e.g. $coef(m, \epsilon_{12})$ results in a multivector which contains the coeffcient of the blade $\epsilon_{12}$ of the multivector $m$ in the scalar part. |

#### Functions to optimize the underlaying expressions
| symbol      | description |
| :---------- | ------------ |
| simplify()  | simplifies the underlying expression. Helpful in debugging to see if structural zeroes are created or unexpected values might be caused by compounded numerical errors. |


#### Scalar functions
| symbol      | description |
| :---------- | ------------ |
| atan2(x,y)  | arctansgent 2 (Converts the coordinates (x,y) to coordinates (r, theta) and returns the angle theta as the couterclockwise angle in radians between -pi and pi of the point (x,y) to the positive x-axis.)|
| sin(x)      | sine |
| cos(x)      | cosine |
| tan(x)      | tangent |
| atan(x)     | arctangent |
| asin(x)     | arcsine |
| acos(x)     | arccosine |
| abs()       | absolute value of a scalar only ||
| sign(x)     | -1 if x<0 else 1 |

### Symbols
| symbol           | latex        | Unicode      | description |
| :--------------: | ------------ | ------------ | ----------- |
| &#x03C0;         | \pi        | \u03C0         | Ludolphs- or circle constant  Math.PI |
| &#x0049;         | I          | \u0049         | Pseudoscalar - implementation dependend on the algebra |

## Algebras

Each algebra has to define a dual operator. Using the Hodge-dual makes such a definition dependend from the choice of the basis.

### PGA - projective geometric algebra Cl(3,0,1)

This algebra contains flat objects only.

#### Operators

The dual operator is defined by the Hodge Dual. Using the euclidean split it admits the closed form expression $\tilde{A_I}E_3+\epsilon_0\hat{\tilde{A_E}}E_3$ with $A_I=idle(A), A_E=euclid(A) $.

The inverse operator is implemented by analysing the type of the mulitivector and switching automatically between different implementations. Not all multivectors have an inverse e.g. specific points at infinity or pure idle lines. Inverses are only determined for extrinsic orientation types. The inverse of a plane is the same plane. The inverse of an axis and of a point only changes the sign. The inverse of a motor is the reverse (normalization of the motor is a precondition which is not tested during compiletime and also not tested during runtime) and the most complex inverse is needed for a general bivector. For this, the euclidean split of the squared (pseudo) norm $B\tilde{B} = \lvert B \rvert^2 = a+b\epsilon_{0123}$ is used. This is a study number corresponding to a dual number. The dual number inverse is $\frac{1}{a+b\epsilon_{0123}} = \frac{1}{a}+\frac{b}{a^2}\epsilon_{0123}$. Multiplying by $\tilde{B}$ results in $\frac{1}{B}=(\frac{1}{a}-\frac{b}{a^2}\epsilon_{0123})\tilde{B}$.

#### Symbols

| symbol           | latex        | Unicode      | description |
| :--------------: | ------------ | ------------ | ----------- |
| &#x03B5;&#x2080; | \epsilon_0 | \u03B5\u2080 | base vector with physical unit 1/[length] e.g. 1/m. It represents the origin in intrinsic representation. |
| &#x03B5;&#x2081; | \epsilon_1 | \u03B5\u2081 | base vector representing x direction, dimensionless (the corresponding coefficients have the unit of a length).|
| &#x03B5;&#x2082; | \epsilon_2 | \u03B5\u2082 | base vector representing y direction, dimensionless (the corresponding coefficients have the unit of a length). |
| &#x03B5;&#x2083; | \epsilon_3 | \u03B5\u2083 | base vector representing z direction, dimensionless (the corresponding coefficients have the unit of a length). |
| &#x0045;&#x2083; | E_3        | \u0045\u2083 | Euclidean pseudoscalar &#x03B5;&#x2081; &#x2227; &#x03B5;&#x2082; &#x2227; &#x03B5;&#x2083; It represents the point at the origin in extrinsic representation. |
| &#x0049;         | I          | \u0049       | Pseudoscalar &#x03B5;&#x2080;  &#x2227; &#x03B5;&#x2081; &#x2227; &#x03B5;&#x2082; &#x2227; &#x03B5;&#x2083; &#x2227; |

#### Geometric objects with intrinsic orientation type

The orientation type of the following objects corresponds with the so called outer product null space representation (OPNS), sometimes also named as "point based" representation.

Orthogonal reflection of objects from this type results in inversion of the orientation. Reflection of objects inside the reflection plane do not changed its orientation. Therefore these objects are handedness-preserving under reflection on planes.

Homogeneous/directed points are defined as:

| object | grade | formula | description |
| :---------- | :------ | :-------- | ----------- |
| point | 1 |  $\displaystyle p = e_0 + \vec{x}$ | |
| 0D direction | 1 | $\displaystyle p = \vec{x}$ | This is the direction of the vanashing point. |

and from this, the following geometric objects can be created by joining the points (using the wedge-operator):

| object | grade | formula | description |
| :---------- | :------ | :-------- | ---------------- |
| spear (join line) | 2 |  $\displaystyle l = P_2\wedge P_1 = \vec{n}\wedge Q = \vec{n}\cdot Q$ | The line points from $p_1$ to $p_2$, or is defined by one point $Q$ and an euclidean direction vector $\vec{n}$. The coefficients directly correspond to Plucker-coordinates. The euclid components build the moment ($m$) and the idle components build the lines direction ($d$) $l = m_x\epsilon_{23} + m_y\epsilon_{13} + m_z\epsilon_{12} + d_x\epsilon_{01 + d_x\epsilon_{02} + d_z\epsilon_{03}}$ . They correspond with polar vectors, can represent local orbits or momenta of points and therefore can be used to represend a force. $F = P \vee f_\infty = \tau_x\epsilon_{23} + \tau_y\epsilon_{13} + \tau_z\epsilon_{12} + f_x\epsilon_{01 + f_x\epsilon_{02} + f_z\epsilon_{03}}$ |
| 1D direction  | 2 | $\displaystyle d = \vec{n}\wedge E_3= \vec{n}^{\ast} = n_x\epsilon_{23}+n_y\epsilon_{13}+n_z\epsilon_{12}$  | A 1D direction is an oriented line through the origin, represented by a nonzero vector. It is a one-dimensional subspace, not the vector's coordinates. The vector is merely a representative of that direction. It results from the intersection of two planes. It corresponds to an so called axial vector (pseudovector).|
| plane | 3 |   $\displaystyle \pi = p_1\wedge p_2\wedge p_3 = p\wedge\vec{n}^{\ast} =\epsilon_0\wedge\vec{n}^{\ast}+\vec{x}\wedge\vec{n}^{\ast} = \epsilon_0\wedge\vec{n}^{\ast}-(\vec{x}\cdot\vec{n})E_3$ | clockwise  arrangement of the points, defines the plane and the direction of its normal vector. |
| 2D direction | 3 |  | A 2D direction is the direction of an idle plane? |

#### Geometric objects with extrinsic orientation type

The orientation type of the following objects corresponds with the so called commutator product null space representation (CPNS), sometimes also named as "plane-based" representation. For odd motions (mirroring) these elements flip its sign.

| object | grade | formula | description |
| :---------- | :------ | :-------- | --- |
| plane | 1 |  $\displaystyle \pi =\vec{n}+(\vec{x}\cdot\vec{n})\epsilon_0 = \vec{n} - \delta\epsilon_0 = p_3\vee p_2\vee p_1$ | $\delta$ has the dimension of length and represents the distance of the plane to the origin.|
| idle plane | 1 | $\pi = -\epsilon_0$ | The only plane that is fully transltional invariant. |
| 2D direction | 1 |  $\displaystyle d =\vec{n}$ | It is the orientation of a plane through the origin. It can be called free direction and it corresponds to an eudlidean vector. You can transform this object by a motor. This results in a rotated direction only. The translation part of a motor does not affect the transformation of the 1D direction. |

The following objects are constructed by meeting planes (also using the wedge-operator).

| object | grade | formula | description |
| :----- | :---  | -------- | ---------- |
| axis (meet/hyper line) | 2 |  $\displaystyle l=\pi_2\wedge\pi_1=\vec{n}^{\ast}-(\vec{x}\cdot\vec{n}^{\ast})\mathord{\epsilon_0}$ | Build from a pencil of hyperplanes. Normalized can be used as a rotation operator. They correspond to axial vectors and can describe movement velocity (rotations (finite) and translations (idial)). The coefficients directly correspond to Plucker-coordinates. The idle components build the moment ($m$) and the euclid components build the lines direction ($d$): $l =  m_x\epsilon_{01 + m_x\epsilon_{02} + m_z\epsilon_{03}} + d_x\epsilon_{23} + d_y\epsilon_{13} + d_z\epsilon_{12}$ |
| 1D direction (idle line)  | 2 |  $\displaystyle d = \epsilon_0\wedge\vec{n} = \epsilon_0\vec{n}$ (because  $\displaystyle \epsilon_0\cdot\vec{n} = 0$) |  This is the direction of an idle line. It results from an intersection of a plane with an idle plane. It can be used as an axis of translation. It corresponds with so called polar vectors. It changes its sign after mirroring on a plane parallel to the direction (NOT parallel to the normal of the plane!!!).|
| point | 3 | $\displaystyle p=\pi_3\wedge\pi_2\wedge\pi_1=\pi\wedge l=\omega E_3 + \vec{x}\epsilon_0 E_3$ | $\omega$ is the weight. The norm of such a point is its distance to the origin and therefore corresponds to the euclidean length of a the corresponding position vector. |
| 0D direction | 3 | $\displaystyle d= \vec{x}\epsilon_0 E_3 = \vec{x} I$ | This is the direction of the vanshing/idle point. It results from a meet of a line with the idle plane and is common to all lines. It is their vanashing point. They can be seen also as difference between two normalized points $q - p$. This is equivalent to homogeneous coordinates. Use this representation of direction in the context of modeling robots forward kinematics. |

Decomposition of a PGA point $p$ (described as a tri-vector - extrinsic representation) into a point in Euclidean vector representation: $\vec{x}$ can be done by $\displaystyle \vec{x}=(\frac{-p}{\langle p \cdot E_3 \rangle\_0}-E_3)^{-\ast}$.

### CGA - Conformal Geometric Algebra Cl(4,1,0)

This algebra contains flat and round elements.

#### Additional algebra specific symbols

| symbol           | latex        | Unicode      | description |
| :--------------: | ------------ | ------------ | ----------- |
| &#x03B5;&#x2080; | \epsilon_0 | \u03B5\u2080 | base vector representing the origin |
| &#x03B5;&#x1D62; | \epsilon_i | \u03B5\u1D62 | base vector representing the infinity |
| &#x03B5;&#x2081; | \epsilon_1 | \u03B5\u2081 | base vector representing x direction |
| &#x03B5;&#x2082; | \epsilon_2 | \u03B5\u2082 | base vector representing y direction |
| &#x03B5;&#x2083; | \epsilon_3 | \u03B5\u2083 | base vector representing z direction |
| &#x03B5;&#x208A; | \epsilon_+ | \u03B5\u208A |  | 0.5&#x03B5;&#x1D62; - &#x03B5;&#x2080; |
| &#x03B5;&#x208B; | \epsilon_- | \u03B5\u208B |  | 0.5&#x03B5;&#x1D62; + &#x03B5;&#x2080; |
| &#x0045;&#x2080; | E_0        | \u0045\u2080 | Minkowski bivector (is its own inverse) | &#x03B5;&#7522; &#x2227; &#x03B5;&#8320;|
| &#x0045;&#x2083; | E_3        | \u0045\u2083 | Euclidean pseudoscalar | &#x03B5;&#x2081; &#x2227; &#x03B5;&#x2082; &#x2227; &#x03B5;&#x2083;     |
| &#x0049;         | I          | \u0049       | Pseudoscalar &#x03B5;&#x1D62; &#x2227; &#x03B5;&#x2081; &#x2227; &#x03B5;&#x2082; &#x2227; &#x03B5;&#x2083; &#x2227; &#x03B5;&#x2080; |

#### Useful equations between some of the above symbols
&#x03B5;&#x2080;&#x0045;&#x2080;=-&#x03B5;&#x2080;, &#x0045;&#x2080;&#x03B5;&#x2080;=&#x03B5;&#x2080;, &#x03B5;&#x1D62;&#x0045;&#x2080;=&#x03B5;&#x1D62;, &#x0045;&#x2080;&#x03B5;&#x1D62;=-&#x03B5;&#x1D62;, &#x0045;&#x2080;&#x00B2;=1, &#x03B5;&#x2080;&#x00B2;=&#x03B5;&#x1D62;&#x00B2;=0, &#x03B5;&#x208A;&#x00B2;=1, &#x03B5;&#x208B;&#x00B2;=-1, &#x03B5;&#x208A;&#x22C5;&#x03B5;&#x208B;=0

#### Euclidean elements used to create geometric objects
| object | grade |  formula |
| :---------- | :---- | :----------------- |
| scalar | 0 | $\bf{s} = s$ |
| (euclidean) vector | 1 | $\displaystyle\vec{x}, \vec{d} = \vec{x}\_1 - \vec{x}\_2$ |
| (euclidean) bivector | 2 | $\displaystyle \vec{m} = \vec{x}\_1 \wedge \vec{x}\_2$ |
| (euclidean) trivector | 3 | $\displaystyle \vec{w} = \vec{x}\_1 \wedge \vec{x}\_2 \wedge \vec{x}\_3 = \vec{m} \wedge \vec{x}\_3$ |

These euclidean elements are not transformed properly by versors with a sandwichproduct.

#### Geometric objects with intrinsic orientation type

The orientation type of these objects corresponds with the so called outer product null space representation (OPNS), sometimes also named as "direct" representation.

Round points can be created from euclidean parameters/coordinates:

| object | grade |  formula |
| :---------- | :---- | :----------------- |
| round point | 1 |  $\displaystyle P=\vec{x}+\frac{1}{2}\vec{x}^2\epsilon_\infty+\epsilon_0$ |

Joining round points only (using the wedge-operator) produces further round objects. That´s why these geometric objects are called "point-based".

| object | grade | formula |
| :---------- | :------ | :-------- |
| dipole (oriented point pair) | 2 |  $\displaystyle \vec{P}_p=\vec{P}_1\wedge\vec{P}_2$ |
| circle | 3 |  $\displaystyle C=P_1\wedge P_2\wedge P_3 = \vec{Q} + \frac{1}{2} r^2 \vec{m}\epsilon_\infty$ |
| sphere | 4 |  $\displaystyle S=P_1\wedge P_2\wedge P_3\wedge p_4$ |

Joining round points with the point in infinity creates the flat objects:

| object | grade | formula |
| :---------- | :------ |  :---------- |
| flat (homogeneous) point | 2 |  $\displaystyle P_f = P \wedge \epsilon_\infty = (\vec{v}+\epsilon_0)\wedge \epsilon_\infty$ |
| spear (join line) | 3 | $\displaystyle L = P_1 \wedge P_2 \wedge \epsilon_\infty = P \wedge a_1 = \vec{x}\_1 \wedge \vec{x}\_2 \wedge \epsilon_\infty + (\vec{x}\_1 - \vec{x}\_2) E_0 = m \epsilon_\infty + d E_0 $ |
| plane | 4 |  $\displaystyle \pi = P_1 \wedge P_2 \wedge P_3 \wedge \epsilon_\infty = P \wedge a_2$| 

An oriented point can be created from euclidean parameters/coordinates:

| object | grade | type | formula |
| :---------- | :---- | :----| :-------------------- |
| oriented point | 3 | round | 	$$Q=\vec{m}\wedge\vec{v}+(\frac{1}{2}\vec{v}^2\vec{m}-\vec{v}(\vec{v}\cdot\vec{m}))\epsilon_\infty+\vec{m}\epsilon_0-\vec{m}\cdot\vec{v}E_0$$|

#### Geometric objects with extrinsic orientation type

The orientation type of these objects corresponds with the inner product null space representation (IPNS), sometimes named as "dual" representation.

Spheres can be created from euclidean parameters/coordinates:

| object | grade |  formula | description |
| :---------- | :---- |  :---------- | -------------------|
| sphere | 1 |  $\displaystyle S = P - \frac{1}{2} r^2\epsilon_{\infty}  = \vec{x} + \frac{1}{2}(\vec{x}^2 - r^2)\epsilon_\infty + \epsilon_0$ | $p$ is a point of extrinsic orientation type |

Further round objects are constructed by intersection of spheres (using the wedge-operator). That´s why these geometric objects are called "sphere-based".

| object | grade |  formula |
| :---------- | :------ | :-------------|
| circle  | 2 |  $\displaystyle S = S_1 \wedge S_2 = S \wedge \pi = \epsilon_0 \wedge \vec{n} + (\vec{x}\cdot\vec{n})E_0 + \vec{x} \wedge \vec{n} + ((\vec{x}\cdot\vec{n})\vec{x}-\frac{1}{2}(\vec{x}^2-r^2)\vec{n})\wedge \epsilon_\infty)$ |
| oriented point | 2 | $\displaystyle Q = \vec{n}\wedge\vec{x} + (\frac{1}{2}\vec{x}^2\vec{n}-\vec{x}(\vec{x}\cdot\vec{n}))\epsilon_\infty+\vec{n}\epsilon_0-(\vec{x}\cdot\vec{n})E_0$|
| point pair | 3 |  $\displaystyle P_p = S_1 \wedge S_2 \wedge S_3 = (\epsilon_0 \wedge \vec{n} + \vec{x} \wedge \vec{n} \wedge E_0 + \vec{x} \cdot \vec{n} - (\vec{x}\cdot\vec{n})\vec{n} - \frac{1}{2}(\vec{x}^2+r^2)\vec{n})\wedge\epsilon_\infty)E_3 = (\vec{p}-\frac{1}{2}r^2\epsilon_\infty)\wedge (-\vec{p}\cdot\vec{n}/(E_3\epsilon_\infty)) $ |
| point  | 4 |  $\displaystyle P = S_1 \wedge S_2 \wedge S_3$ |

Different to PGA there are spheres which do not intersect and further flat geometric objects are determined otherwise.

| object | grade | formula | remarks |
| :---------- | :------ | :-------------| :-------------|
| plane  | 1 | $\displaystyle \pi = \vec{x} + d\epsilon_\infty = \vec{n}+(\vec{x}\cdot\vec{n})\epsilon_\infty$ | $d$ is ar real number representing the signed distance to the origin |
| axis (meet line) | 2 | $\displaystyle L = \pi_1\wedge\pi_2 = (\vec{n}+(\vec{x}\wedge\vec{n})\epsilon_\infty)E_3$ | |
| flat point | 3 | $\displaystyle P_f = \pi_1 \wedge \pi_2 \wedge \pi_3 = (\vec{x}\wedge \epsilon_\infty-1)E_3$|

#### Attitudes and tangents

| object | grade |  formula |
| :---------- | :------ | :-------------|
| scalar attitude | 1 | $\displaystyle a_0 = r \epsilon_\infty $ |
| vector attitude | 2 | $\displaystyle a_1 = \vec{x} \wedge \epsilon_\infty = v \wedge \epsilon_\infty $ |
| bivector attitude | 3 | $\displaystyle a_2 = \vec{x}\_{1} \wedge \vec{x}\_{2} \wedge \epsilon_\infty = m \wedge \epsilon_\infty$ |
| trivector attitude | 4 |$\displaystyle a_2 = \vec{x}\_{1} \wedge \vec{x}\_{2} \wedge \vec{x}\_{3} \wedge \epsilon_\infty = w \wedge \epsilon_\infty$|

## command line tool

## Export plain c-code
#### Example
The following example code in Java transpiles a given program written in our DSL into plain c-code.
```
import de.dhbw.rahmlab.dsl4ga.impl.truffle.api.TruffleProgram;
import de.dhbw.rahmlab.dsl4ga.impl.truffle.api.TruffleProgramFactory;
import de.orat.math.gacalc.api.GAFunction;
import java.net.URL;
...
TruffleProgramFactory fac = new TruffleProgramFactory();
TruffleProgram prog = fac.parse(gafile_url);
GAFunction func = prog.invokeSymAsFunction();
func.generateC(output-folder, "gen.c");
```
"gafile_url" is the url of a ga-file containing a program written in the GA DSL.
"gen.c" is the file name of the generated c-source-file
"output-folder" is the folder write the generated c-source-file written into.

## Dev Docs / Implementation notes
### How to create a new Builtin?
In `DSL4GA_Impl_Truffle`:

- Go to package: `de.dhbw.rahmlab.dsl4ga.impl.truffle.features.builtinFunctionDefinitions.nodes.builtins`
	- Make a new class similar to the existing ones.

- Go to class: `de.dhbw.rahmlab.dsl4ga.impl.truffle.features.builtinFunctionDefinitions.runtime.BuiltinRegistry`
	- Register yor Builtin in `installBuiltins()` similar to the existing ones.

If the name of the Builtin class is “Abs”, the Builtin function in the DSL will be “abs”.

## Dev Docs / Netbeans Plugin
### New algebra added
If a new algebra was added to GACasADi, in order to use its constants in the syntax highligter, rebuild and reinstall [netbeans-ocga](https://github.com/orat/netbeans-ocga).

### Changes in Truffle -> LSP
If changes occured in Truffle with effects to the LSP and you want to use them in Netbeans. Execute the following steps in this sequence:
- Rebuild DSL4GA_Impl_Truffle.
- Rebuild DSL4GA_LSP.
- Rebuild netbeans-ocga.
- Reinstall netbeans-ocga in Netbeans.
- Restart Netbeans.


## Next Steps
- symbolically optimizing expressions with many trigometric functions (mainly working, but more testing needed)
- adding G6 - Cl(6,0,0) and Cl(3,0,0) algebras
- adding syntax for using of matrices
- adding operators and built-ins for symbolic derivation and algorithmic differentiation
- adding builtins for symbolic (implemented with Maxima) and numeric (implementy with Casadi) zerofinding, e.g. for singularity detection in robotics
- adding more smart-editing features based on the language-agnostic LSP from GraalVM, completion of the implementation of a language-specific LSP
- adding more debugging features e.g. showing the complete stacktrace polyglot till inside the native [CasADi](https://web.casadi.org/) libraries by building to LLVM
- completing the design of a type-system and its implementation (intrinsic sub-types of multivector: scalar, bivector, trivector, ...)
- Hyperwedge product implementation following [DeKeninck2020] to speed up program execution
- execution speed benchmarks, especially to compare FAST- and TRUFFLE-implementation, autogenerated C-Code, ...

