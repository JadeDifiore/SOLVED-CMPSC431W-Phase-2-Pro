Download Link: https://assignmentchef.com/product/SOLVED-CMPSC431W-Phase-2-Pro

<p></p>
<p>
	<span><strong>CMPSC431W Phase 2 Progress Review</strong></span>
</p>
<div class="single-post">
	<p>
		<br>
	</p>
	<ol>
		<li>
			<span>The Pendulum Problem&nbsp;</span><span>In class, we discussed how the second-order differential equation describing the motion of a simple pendulum can be treated as the two separate differential equations shown</span>
		</li>
	</ol>
	<p>
		<span>where&nbsp;</span><em><span>g</span></em><span>&nbsp;is the acceleration due to gravity, 9</span><em><span>.</span></em><span>81 m</span><em><span>/</span></em><span>s</span><span>2</span><span>,&nbsp;</span><em><span>L</span></em><span>&nbsp;is the length of the pendulum, and&nbsp;</span><em><span>θ</span></em><span>&nbsp;is the an- gular position relative to the vertical axis. Recall that for a simple pendulum, we neglect complicating factors like the weight of the connecting rod, friction at the hinge, and air resistance. Your task is to write a script. to study the motion of such a pendulum.</span>
	</p>
	<ul>
		<li>
			<span>Before you start programming, write down the discretized governing equations for this problem using the explicit (forward) Euler method. Use subscripts&nbsp;</span><em><span>k&nbsp;</span></em><span>and&nbsp;</span><em><span>k&nbsp;</span></em><span>+ 1 to denote the known values at step&nbsp;</span><em><span>k&nbsp;</span></em><span>and the values to be determined at step&nbsp;</span><em><span>k&nbsp;</span></em><span>+ 1. Remember, when using explicit Euler, the terms on the right-hand side should always reflect information from time step&nbsp;</span><em><span>k</span></em><span>.</span>
		</li>
		<li>
			<span>For a pendulum with length&nbsp;</span><em><span>L</span></em><span>&nbsp;= 1 m starting from rest position&nbsp;</span><em><span>θ</span></em><span>0</span><span>&nbsp;=&nbsp;</span><em><span>π</span></em><em><span>/</span></em><span>3 at&nbsp;</span><em><span>t</span></em><span>&nbsp;= 0, calculate the angular position,&nbsp;</span><em><span>θ</span></em><span>, angular velocity,&nbsp;</span><em><span>ω</span></em><span>, and angular acceleration,&nbsp;</span><em><span>α</span></em><span>, up to time&nbsp;</span><em><span>t&nbsp;</span></em><span>= 20 s with</span>
		</li>
	</ul>
	<p>
		<span>∆</span><em><span>t&nbsp;</span></em><span>= 0</span><em><span>.</span></em><span>005 s. Using the velocity and position values, calculate the total energy per unit mass of the pendulum at each timestep. The total energy per mass,&nbsp;</span><em><span>E</span></em><em><span>total</span></em><span>, is the sum of potential and kinetic energy as shown below</span>
	</p>
	<p>
		<span>where&nbsp;</span><em><span>h</span></em><span>, the vertical displacement from the rest position, is a function of&nbsp;</span><em><span>θ&nbsp;</span></em><span>and&nbsp;</span><em><span>L</span></em><span>.</span>
	</p>
	<ul>
		<li>
			<span>Plot your three kinematics vectors—position, velocity, and acceleration vs. time—on the same axis. In a separate figure window, plot the total energy of the pendulum vs.</span>
		</li>
		<li>
			<span>Repeat this experiment to generate a second set of plots, but this time, treat Equation&nbsp;</span>2&nbsp;<em><span>implicitly&nbsp;</span></em><span>as explained in class. That is, the calculation of the angular position at the next step,&nbsp;</span><em><span>θ</span></em><span>(</span><em><span>k&nbsp;</span></em><span>+ 1), should be based of the newly-calculated velocity at the next step,&nbsp;</span><em><span>ω</span></em><span>(</span><em><span>k&nbsp;</span></em><span>+ 1), on the right-hand</span>
		</li>
	</ul>
	<p>
		<span>side as opposed to the current velocity,&nbsp;</span><em><span>ω</span></em><span>(</span><em><span>k</span></em><span>). As a reminder, this leads to a “semi-implicit” approach overall since we’re still treating Equation explicitly.</span>
	</p>
	<ul>
		<li>
			<span>Using your plots to support your discussion, does forward Euler conserve energy over time? Does using a smaller timestep size, ∆</span><em><span>t &lt;&nbsp;</span></em><span>0</span><em><span>.</span></em><span>005, change this behavior? Include the correspond- ing plots in your report to back up this Does the semi-implicit method tested in Part</span>
		</li>
	</ul>
	<p>
		<span>(d) conserve energy? Why or why not?</span>
	</p>
	<p>
		<span>Note:&nbsp;</span><span>Although you’re encouraged to experiment with different simulation parameters (e.g., length, initial position, timestep size) to generate interesting results for your report, please turn in the version of your code with the values listed in Part (b) and&nbsp;</span><em><span>g</span></em><em><span>&nbsp;&nbsp;</span></em><span>= 9</span><em><span>.</span></em><span>81 m</span><em><span>/</span></em><span>s</span><span>2</span><span>&nbsp;using explicit Euler only. &nbsp;Don’t forget to include any necessary plots in your report from this week forward!</span>
	</p>
	<ol start="2">
		<li>
			<span>DNA Analysis.&nbsp;</span><span>In class, we talked about how DNA is good example of how a huge amount of information can be stored in a In this problem, you’ll use iteration and logical expressions to analyze a segment of human DNA stored as a 1-D array. For the sake of programming convenience, the DNA provided to you on CCLE uses numeric values instead of the usual alphabetic abbreviations (A, C, G, and T) as shown in the key below.</span>
		</li>
	</ol>
	<p>
		<span>Your task is to write a script. to calculate the lengths of every protein-coding segment in the DNA as shown in the example below.</span>
	</p>
	<p>
		<span>C&nbsp;&nbsp;&nbsp; T&nbsp;&nbsp;&nbsp; A&nbsp;&nbsp;&nbsp; A&nbsp;&nbsp;&nbsp; T&nbsp;&nbsp;&nbsp; G&nbsp;&nbsp;&nbsp; A&nbsp;&nbsp;&nbsp; C&nbsp;&nbsp;&nbsp; C&nbsp;&nbsp;&nbsp; T&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; A&nbsp;&nbsp;&nbsp; G&nbsp;&nbsp;&nbsp; A … 2&nbsp;&nbsp;&nbsp; 4&nbsp;&nbsp;&nbsp;&nbsp; 1&nbsp;&nbsp;&nbsp;&nbsp; 1&nbsp;&nbsp;&nbsp;&nbsp; 4&nbsp;&nbsp;&nbsp;&nbsp; 3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1&nbsp;&nbsp;&nbsp; 2&nbsp;&nbsp;&nbsp;&nbsp; 2&nbsp;&nbsp;&nbsp;&nbsp; 4&nbsp;&nbsp;&nbsp; 1&nbsp;&nbsp;&nbsp;&nbsp; 3&nbsp;&nbsp;&nbsp;&nbsp; 1 …</span>
	</p>
	<ul>
		<li>
			<span>Begin by downloading the segment of DNA from CCLE (mat)&nbsp;</span><em><span>into your current working directory</span></em><span>. Next, load the file into MATLAB using the load function as shown below.</span>
		</li>
	</ul>
	<p>
		<span>load(‘chr1_sect.mat’);</span>
	</p>
	<p>
		<span>Experiment with this syntax in the command window. Notice that even though there’s no vari- able assignment, MATLAB automatically creates a variable called DNA which your script. now has access to.</span>
	</p>
	<ul>
		<li>
			<span>Iterate through the codons (the three-base segments shown above) in your DNA vector until you identify the location of the start codon: ATG (or [1 4 3] after conversion). After finding the start codon, continue iterating until reaching the first stop codon: either TAA, TAG, or TGA. Record the length of this protein-coding segment in a new array and begin looking for the next start We’ll ignore any new start codons that may appear before we first encounter one of the stop codons.</span>
		</li>
	</ul>
	<p>
		<span>Note:&nbsp;</span><span>Remember, it’s only meaningful to compare&nbsp;</span><em><span>intact&nbsp;</span></em><span>codons (sets of three) starting from the first element in our vector (we’ll assume this is the only biologically-correct reading frame). For example, dna(1:3) and dna(4:6) are valid groupings; dna(2:4), which splits up two codons, is not valid.</span>
	</p>
	<ul>
		<li>
			<span>After reaching the end of the DNA vector, print the following statistics to the command window in the format shown below (don’t panic, these values are for illustration only):</span>
		</li>
	</ul>
	<p>
		<span>Total Protein-Coding Segments: 1300 Average Length: 99.11</span>
	</p>
	<p>
		<span>Maximum Length: 1200</span>
	</p>
	<p>
		<span>Minimum Length: 9</span>
	</p>
	<p>
		<span>Where the lengths all reflect the number of bases.</span>
	</p>
	<ul>
		<li>
			<span>Using your results from Part (c) , what percentage of this DNA is directly used in the protein- coding process (including the start and stop codons)? What is the&nbsp;</span><em><span>most&nbsp;</span></em><span>frequently and&nbsp;</span><em><span>least&nbsp;</span></em><span>frequently used stop codon (we’re only interested in counting the stop codons that terminate a protein-coding segment, not any that may be floating around in between these segments)? In the method outlined above, a generic sequence like ATG</span><em><span>.</span></em><span>&nbsp;</span><em><span>. .&nbsp;</span></em><span>ATG</span><em><span>.</span></em><span>&nbsp;</span><em><span>. .&nbsp;</span></em><span>TAG would yield the number of bases between the&nbsp;</span><em><span>first instance&nbsp;</span></em><span>of ATG and the stop codon TAG, since we ignore any new start codons that may appear while searching for a stop codon. In detailed words or pseudocode in the report only, how would you modify your algorithm to allow the starting point of a protein- coding segment to be updated such that cases like this yielded the number of bases between the&nbsp;</span><em><span>last or most recent instance&nbsp;</span></em><span>of ATG and the stop codon?</span>
		</li>
	</ul>
	<p>
		<span>Note:&nbsp;</span><span>Please include the chr1_sect.mat in your .zip file when submitting. You’re welcome to use the built in MATLAB function mean, max, and min if you find them helpful. As with all things programming, it’s&nbsp;</span><em><span>much&nbsp;</span></em><span>easier to start with a small test case where you know the answer first! Try creating your own DNA vector with the numbers in the above examples and confirm that you recover the correct answer before using using the full sequence stored in chr1_sect.mat.</span>
	</p>
	<p>
		<span>Using the naming convention presented in the syllabus, submit&nbsp;</span><span>two&nbsp;</span><span>separate files to the CCLE course web- site: (1) a .pdf of your written report and (2) a .zip file containing all of the MATLAB files written for the assignment. Remember to use good coding practices by keeping your code organized, choosing suitable variable names, and commenting where applicable. Any of your MATLAB .m files should contain a few comment lines at the top to provide the name of the script, a brief description of the function of the script, and your name and UID.</span>
	</p>
	<p>
		
	</p>
	<p>
		<br>
	</p>
	<p>
		<br>
	</p>
            </div>
        

Contact Email: Contact@assignmentchef.com