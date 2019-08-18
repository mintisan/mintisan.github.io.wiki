## Q

- 变换(Transform) -> 傅里叶变换(Fourier Transform) -> 傅里叶级数(Fourier Series) -> 傅里叶快速变换(Fast Fourier Transform)
- FFT 和 DFT 有啥区别？
- FFT 目前的主流实现方式有哪些(Cooley-Tukey algorithm)？速度最快的方式？代码空间最省的方式？

## Tutorial

- [傅里叶分析之掐死教程（完整版）更新于2014.06.06](https://zhuanlan.zhihu.com/p/19763358)
- [What Makes a Fourier Transform Fast?](https://www.algorithm-archive.org/contents/cooley_tukey/cooley_tukey.html)
- http://www.katjaas.nl/fourier/fourier.html
- [FFT Tutorial](http://www.ele.uri.edu/~hansenj/projects/ele436/fft.pdf)
- [Fast Fourier Transform and MATLAB Implementation](https://www.utdallas.edu/~dlm/3350%20comm%20sys/FFTandMatLab-wanjun%20huang.pdf)
- [Cooley–Tukey FFT algorithm Wikipedea](https://www.wikiwand.com/en/Cooley%E2%80%93Tukey_FFT_algorithm)
- [Fast Fourier Transform and MATLAB Implementation](https://www.utdallas.edu/~dlm/3350%20comm%20sys/FFTandMatLab-wanjun%20huang.pdf)
- [How to Interpret FFT results – complex DFT, frequency bins and FFTShift](http://www.gaussianwaves.com/2015/11/interpreting-fft-results-complex-dft-frequency-bins-and-fftshift/)
- [How to Interpret FFT results – obtaining Magnitude and Phase information](http://www.gaussianwaves.com/2015/11/interpreting-fft-results-obtaining-magnitude-and-phase-information)
- [FFT and Spectral Leakage](http://www.gaussianwaves.com/2011/01/fft-and-spectral-leakage-2/)
- [How to plot FFT using Matlab – FFT of basic signals : Sine and Cosine waves](http://www.gaussianwaves.com/2014/07/how-to-plot-fft-using-matlab-fft-of-basic-signals-sine-and-cosine-waves/)
- [Generating Basic signals – Square Wave and Power Spectral Density using FFT](http://www.gaussianwaves.com/2014/07/generating-basic-signals-square-wave-and-power-spectral-density-using-fft/)
- [Generating Basic signals – Rectangular Pulse and Power Spectral Density using FFT](http://www.gaussianwaves.com/2014/07/generating-basic-signals-rectangule-pulse-and-power-spectral-density-using-fft/)
- [Generating Basic Signals – Gaussian Pulse and Power Spectral Density using FFT](http://www.gaussianwaves.com/2014/07/generating-basic-signals-gaussian-pulse-and-power-spectral-density-using-fft/)
- [Chirp Signal – Frequency Sweeping – FFT and power spectral density](http://www.gaussianwaves.com/2014/07/chirp-signal-frequency-sweeping-fft-and-power-spectral-density/)
- [Constructing the Auto Correlation Matrix using FFT](http://www.gaussianwaves.com/2015/05/auto-correlation-matrix-in-matlab/)


## Paper

- [An algorithm for the machine calculation of complex Fourier series](https://www.eit.lth.se/fileadmin/eit/courses/eit085f/Cooley_Tukey_An_Algorithm_for_the_Machine_Calculation_of_Complex_Fourier_Series_Math_of_Comp_1965.pdf)

## Example

- [Fast Fourier transform](https://rosettacode.org/wiki/Fast_Fourier_transform) : Calculate the   FFT   (Fast Fourier Transform)   of an input sequence.



## Library

- [FFTW](http://www.fftw.org) : FFTW is a C subroutine library for computing the discrete Fourier transform (DFT) in one or more dimensions, of arbitrary input size, and of both real and complex data (as well as of even/odd data, i.e. the discrete cosine/sine transforms or DCT/DST). We believe that FFTW, which is free software, should become the FFT library of choice for most applications.
- [FFTSS](https://www.ssisc.org/fftss/index.en.html) : FFTSS is an open source library for computing the Fast Fourier Transform. Since FFTW is already the de facto standard FFT library, we made the interfaces of this library almost compatible with those of FFTW. This makes it easy to run your applications coded for FFTW.
- [KISS FFT](https://github.com/mborgerding/kissfft) : a Fast Fourier Transform (FFT) library that tries to Keep it Simple, Stupid
