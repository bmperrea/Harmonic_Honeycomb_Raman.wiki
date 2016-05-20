Welcome to the world of computing dynamic spectra. Here is a guide on getting started the way I did.

### Background ###
All codes here assume some knowledge of condensed matter physics, such as the tight-binding approach from second-quantization. To get started one can consider some simple band structures such as graphene. At the time of writing a good resource is [these short notes](http://www-personal.umich.edu/~sunkai/teaching/Fall_2012/chapter3_part7.pdf) or the book by [Andrei Bernevig](https://books.google.com/books/about/Topological_Insulators_and_Topological_S.html?id=wOn7JHSSxrsC&source=kp_cover), both of which go into some more exciting topological physics as well. 

### Warmup ###
Once you are comfortable with this description, a great warm up to what I do here is to plot the density of states (DOS) of graphene in Matlab. I have a code that do that here called [graphene1.m](https://github.com/bmperrea/Harmonic_Honeycomb_Raman/blob/master/graphene1.m). This code just loops over a set of k-points and counts the number of states at each energy. Try running: `graphene1(500,100);`. A plot of the DOS of graphene will be created.

### Optimization ###
To demonstrate the speed gain gotten by vectorizing the problem, I have written another code called [graphene5.m](https://github.com/bmperrea/Harmonic_Honeycomb_Raman/blob/master/graphene5.m). Try running `tic; graphene1(2000,100); toc;` The tic and toc commands lead to a display of the time taken. Now compare with 'graphene5'. On my machine I get a speedup factor or around 6. 

Comments: Further speedups can be obtained by sampling the momentum vector along the unit vectors directly so that all of the sampled points are in the BZ. However, the vectorization speedup can only be used when an analytic (explicit) expression for the energies can be obtained, and for unit cells larger than 4 one has to go back to looping to be able to call `eig` for each Hamiltonian (Bogoliubov-DeGennes) matrix. For the hyperhoneycomb lattice my code uses this speedup (unit cell has four sites) but in most cases I resort to looping and calling `eig`.

An analytic expression for the DOS of graphene (as well as a related correlation function) can be found in Appendix E of the [file "Brent_OralExamPaper"](https://github.com/bmperrea/Harmonic_Honeycomb_Raman/blob/master/Brent_OralExamPaper.pdf), which is part of this repository. This can be used to reference the speed of the calculation from an analytic expression (in terms of well-tabulated elliptic integrals) with the more general codes described and used here.