Welcome to the world of computing dynamic spectra. Here is a guide on getting started the way I did.

All codes here assume some knowledge of condensed matter physics, such as the tight-binding approach from second-quantization. To get started one can consider some simple band structures such as graphene. At the time of writing a good resource is [these short notes](http://www-personal.umich.edu/~sunkai/teaching/Fall_2012/chapter3_part7.pdf) or the book by [Andrei Bernevig](https://books.google.com/books/about/Topological_Insulators_and_Topological_S.html?id=wOn7JHSSxrsC&source=kp_cover), both of which go into some more exciting topological physics as well. 

Once you are comfortable with this description, a great warm up to what I do here is to plot the density of states (DOS) of graphene in Matlab. I have a code that do that here called [graphene.m](https://github.com/bmperrea/Harmonic_Honeycomb_Raman/blob/master/graphene.m). This code just loops over a set of k-points and counts the number of states at each energy. Try running: `tic; graphene(1,1,1,1000,100); toc;` The tic and toc commands lead to a display of the time taken. 

Challenge: Try to rewrite this code in a way that computes the energies in a vectorized way (input the kx and ky vectors directly into the energy equations) and then use the hist function to find the DOS (you need to transform your Brillouin Zone into a square somehow, or throw out some points. I will try to write a demo later). Notice how much faster it is, and therefore how much smoother you can get the DOS.

