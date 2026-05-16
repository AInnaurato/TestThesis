# [DMA]{acronym-label="DMA" acronym-form="singular+full"} - Background and Principles

### An introduction to metamaterials and their applications in wireless communication

#### Metamaterials

To describe their interaction with electromagnetic waves,any material
can be averaged by two macroscopic electromagnetic parameters, *electric
permittivity* $\varepsilon$ and *the magnetic permeability* $\mu$. From
the electromagnetic point of view, the wavelength, $\lambda$ determines
whether a collection of atoms or other objects can be treated a
material. The electromagnetic parameters $\varepsilon$ and $\mu$ need
not to arise from the response of atoms or molecules but any collection
of objects whose size and spacing are much smaller than $\lambda$ can be
described by an $\varepsilon$ and $\mu$ [@negative]. Their values is
determined by scattering properties of the structured objects. In this
electromagnetic point of view, creating a assembly of macroscopic
engineered structures is the creation of an artificial material, also
called metamaterials.

Metamaterials can be engineered to offer electromagnetic properties that
are difficult or impossible to achieve with conventional natural
materials. They yield new opportunities to realize physical phenomena
such as artificial magnetism and negative refractive index [@negative].

The two-dimensional counterpart of metamaterials, metasurface, is much
easier to be fabricated and utilized. It has the capacity to manipulate
electromagnetic wavefront. This is due to the interaction between an
electromagnetic wave and these meta-atoms and the way they are arranged.
In many cases, the lattice constants of these ultrathin structures are
much smaller than wavelengths of interest, and thus one can consider
these systems homogeneous metasurfaces with [EM]{acronym-label="EM"
acronym-form="singular+full"} properties determined by constituent
meta-atoms [@BookMeta].Several applications have been developed over the
past few years to engineer electromagnetic waves including, wavefront
shaping, polarization conversion and radiation control or energy
concentration [@Metasurfaces]. Their effective parameters can be
tailored to realize a desired transformation on the transmitted,
received or reflected [EM]{acronym-label="EM"
acronym-form="singular+short"} waves.

Metasurfaces can take many forms, including reconfigurable,
programmable, reciprocal, nonreciprocal and signal-boosting engineered
surfaces that are capable of steering electromagnetic waves
[@metasurfacesInwireless]. They represent an emerging technology for
tailored and advanced coding of electromagnetic waves.

Metasurfaces have drawn enormous attention due to their potential in
wave processing across a wide range of frequencies from microwaves to
terahertz. Their ability to handle with the frequency band between 30
GHz and 300 GHz, denoted as the mmWave spectrum
($1 \text{mm} \le \lambda  \le10\text{mm}$ ), is an interesting property
in wireless communication. MmWave spectrum constitutes a substantial
portion of the unused frequency spectrum, which is an important resource
for future wireless communication systems in order to fulfill the
escalating capacity [@microwaves]. They are considered most favorable
frequency range for wireless communication, due to the relatively low
path loss and small transceiver component sizes
[@metasurfacesInwireless].

To fully exploit their potential in wireless communication, where
channel conditions vary continuously, the ability to dynamically
reconfigure these properties in real time becomes essential. This
naturally leads to the concept of reconfigurable metasurfaces.

#### Reconfigurable Metasurfaces

For future generation wireless communication networks, an important
characteristic will be the transformation of the passive environment to
an active one.

A wireless environment is defined as the set of physical objects that
significantly alter the propagation of [EM]{acronym-label="EM"
acronym-form="singular+short"} waves among communicating devices. In
general, emitted waves undergo attenuation and scattering before
reaching an intended destination. The environment generally has a
negative effect on communication efficiency [@enviro].

To achieve this idea of transform of the passive wireless environment
into an active one, reconfigurable, also called dynamic, metasurfaces
have been envisaged over the past few years. By opposition to
conventional metasurfaces, reconfigurable metasurfaces are metasurfaces
where shape, size, and arrangements of the meta-atoms can be tuned or
altered with external stimuli. Dynamic performance of the metasurface is
essential for modern-day science and technological applications.

They are made of unit cells that are engineered in a way to introduce
properties that are not available in naturally occurring materials. The
specific arrangements and bias of the unit cells determine how the
metasurface transforms how its radiation and/or reflection of the wave
[@metasurfacesInwireless].

The unit cells are loaded by active components such as diodes (e.g
varactor, pin) or transistors that can biased the cell through
[DC]{acronym-label="DC" acronym-form="singular+full"}. The
[DC]{acronym-label="DC" acronym-form="singular+short"} biasing signal is
applied to change the operating point of the diodes and control the
characteristic and response of the unit cells.

Dynamic metasurfaces can operate either in a reflective or a radiative
mode, each giving rise to a distinct class of applications. To
illustrate the reflective case, the next section presents
[IRS]{acronym-label="IRS" acronym-form="singular+full"} as a
representative example. The remainder of the thesis then focuses
exclusively on the radiative case, through the study of Dynamic
Metasurface Antennas (DMAs).

#### Reflective metasurfaces : [IRS]{acronym-label="IRS" acronym-form="singular+full"}

Reflecting surface uses the capacity of metasurfaces to generate
reconfigurable reflection patterns. The common application is to
overcome harsh channel condition and improve the coverage. It can
reflect the incident beams to off-specular direction in a controllable
manner, providing significant enhancement for the received power. A
digital control unit is embedded to be able to tune the metamaterial
elements in order to obtain the desired reflection patterns. The
metasurface acts as a tunable relay.

As a example, let us consider a multiuser [MISO]{acronym-label="MISO"
acronym-form="singular+full"} wireless scheme
(Fig.[1](#fig:RIS){reference-type="ref" reference="fig:RIS"}). Its goal
is to transmit the data $s_k$ to the user $k$ with $k = 1,\ldots,K$.
While designing the overall channel, composite [AP]{acronym-label="AP"
acronym-form="singular+full"} [IRS]{acronym-label="IRS"
acronym-form="singular+short"}-user $k$ channel is thus modeled as a
concatenation of three components, namely, the [AP]{acronym-label="AP"
acronym-form="singular+short"}-[IRS]{acronym-label="IRS"
acronym-form="singular+short"} link ($\mathbf{H}$),
[IRS]{acronym-label="IRS" acronym-form="singular+short"}
metasurface-based reflection ($\mathbf{h}_{r,k}^H \mathbf{Q}$), and
[IRS]{acronym-label="IRS" acronym-form="singular+short"}-user link
($\mathbf{h}_{d,k}^H$) [@RIS].

<figure id="fig:RIS" data-latex-placement="h">
<img
src="82df6146-edcb-4792-b3e4-c5a913fd6860/Images/Part1/IRS_metasurface.png"
style="width:50.0%" />
<figcaption>An metasurface-based IRS-aided multiuser communication
system</figcaption>
</figure>

The signal received at the user $k$ is therefore expressed as
$$\begin{equation}
    y_k = (\mathbf{h}_{r,k}^H \mathbf{Q}\mathbf{H} + \mathbf{h}_{d,k}^H) \sum_{j=1}^K \mathbf{w}_js_j + n_k,
\end{equation}$$ where $\mathbf{Q}$, $\mathbf{w}_j$ , $n_k$ are the
matrix that model the effect of the metasurface reflection on the
incoming signal, the beamforming vector corresponding to $s_j$ and the
[AWGN]{acronym-label="AWGN" acronym-form="singular+full"}, respectively.

An interesting metric to be computed in such a case is the
[SINR]{acronym-label="SINR" acronym-form="singular+full"}. For a given
user, the [SINR]{acronym-label="SINR" acronym-form="singular+short"} is
the ratio between the signal over the interferences caused by the signal
destinated to the other users plus the noise. This metric is important
to assess. Each receiver requires a minimum SINR to successfully decode
the intended signal. If the SINR is too low, the receiver is not able to
recover the data over all the parasitic incomes. The SINR is often
expressed in dB.

In this presented case, the SINR for the user $k$ is given by
$$\begin{equation}
	\rm{SINR}_k = \frac{\left | (\mathbf{h}_{r,k}^H \mathbf{Q}\mathbf{H} + \mathbf{h}_{d,k}^H)\mathbf{w}_k \right |^2}{\sum_{j\neq k}^K\left | (\mathbf{h}_{r,k}^H \mathbf{Q}\mathbf{H} + \mathbf{h}_{d,k}^H)\mathbf{w}_j \right |^2 + \sigma_k^2} .
\end{equation}$$

The objective is often to optimize the transmit power at the AP by
jointly optimize the transmit beamforming at the AP and the reflect
beamforming at the IRS, subject individual SINR constraints at all users
[@RIS].

A key concept in this brief explanation is the importance of the joint
optimization process, not only the transmit beamforming at the AP has to
be optimized but also the reflect beamforming at the IRS. This concept
is a core concept in wireless communication; the whole communication
chain has to be optimized to ensure desired performances.

Based on the application, different types of IRS have been developed in
the literature [@Metasurfaces].

The IRS example highlights a recurring challenge in metasurface-aided
communication: the need for joint optimization across multiple
components of the signal chain. While IRS operates on reflected waves
external to the transceiver, a more integrated approach consists of
embedding reconfigurable metamaterial elements directly into the antenna
structure itself. This is precisely the role of Dynamic Metasurface
Antennas, introduced in the following section.

#### Radiative metasurfaces: Antenna Array

Unlike reflecting surfaces, [DMA]{acronym-label="DMA"
acronym-form="singular+full"} are directly embedded in the
[BS]{acronym-label="BS" acronym-form="singular+full"} and/or the
[UE]{acronym-label="UE" acronym-form="singular+full"}, where they
actively shape the transmitted or received signal itself.

The DMA consists of slots in a waveguide that radiate power from an
initial waveguide excitation, forming a leaky-wave slot antenna
[@Hierarchical]. During transmission, a signal fed at the input port of
the microstrip and propagates as a guided wave along the waveguide. As
it travels, the metamaterial elements distributed along the waveguide
couple energy from the guided mode to free-space radiation modes,
gradually leaking power out of the structure.

The radiated wavefront is therefore determined by the collective,
frequency-dependent response of all elements across all microstrips,
rather than by a dedicated phase shifter at each port as in a
conventional phased array. This is the fundamental distinction of
DMA-based beamforming: reconfigurability is achieved entirely through
the tunable electromagnetic properties of the metamaterial elements
themselves, without requiring any additional analog circuitry
[@AnalysisOfElement; @Hierarchical].

The radiating elements of a DMA are most commonly implemented as
[cELC]{acronym-label="cELC" acronym-form="singular+full"} resonators,
patterned into the conducting wall of the waveguide
(Fig.[2](#fig:CELC){reference-type="ref" reference="fig:CELC"})
[@CELC; @60Ghz]. A cELC is a purely magnetic resonant structure. It is
designed to couple to the transverse magnetic field $\mathbf{H}_z$ of
the $\text{TE}_{10}$ guided mode. It re-radiates as a planar (plane:
$\mathbf{zy}$) magnetic dipole. [@60Ghz].

<figure id="fig:CELC" data-latex-placement="h">

<figcaption>cELC resonator in a conducting waveguide aperture (<span
class="citation" data-cites="60Ghz"></span>,Fig. 4). A <span
class="math inline">TE<sub>10</sub></span> mode is propagating in the
waveguide along <span
class="math inline">$\hat{\mathbf{y}}$</span>.</figcaption>
</figure>

The complementary nature --- coupling to the H-field rather than the
E-field --- provides stronger and more selective coupling to the
waveguide mode, yielding better radiation characteristics than electric
resonator alternatives [@60Ghz; @BookMeta].

The resonant frequency and coupling strength of each cELC can be
conveniently adjusted by modifying its geometry, or dynamically tuned
during operation by loading the element with active components. Common
choices include PIN diodes or varactor diodes, whose operating point is
controlled via a [DC]{acronym-label="DC" acronym-form="singular+full"}
bias signal [@AnalysisOfElement; @60Ghz]. Because these components
consume very little power and require no complex active circuitry, the
DMA can be tuned with extremely low power requirements
[@AnalysisOfElement].

Independent control over each metamaterial element is crucial and
provides the required flexibility for the generation of tailored
radiation patterns. However, achieving this control at the system level
requires a carefully designed hardware architecture that connects the
metamaterial elements to the digital processing chain. Chapter 2
introduces the conventional DMA architecture adopted throughout this
thesis, describing how microstrips, RF chains, and the digital baseband
unit are organized to enable this joint wave-domain and digital
processing.

### DMA Architecture

#### Conventional DMA architecture

The presented architecture, first introduced in
[@shlezinger2019dynamicmetasurfaceantennasuplink], is considered to be
the conventional DMA architecture for [MIMO]{acronym-label="MIMO"
acronym-form="singular+full"} communications.

<figure id="fig:DMA_Arch" data-latex-placement="h">

<figcaption>Conventional DMA architecture</figcaption>
</figure>

In the upper conductor, a microstrip transmission line is connected to
an array of $L$ metamaterial elements that are equally spaced. These
elements have dimensions and spacing that are significantly smaller than
both the free space wavelength $\lambda_0$ and the guided wavelength
$\lambda_g$. The presented DMA
(Fig.[3](#fig:DMA_Arch){reference-type="ref" reference="fig:DMA_Arch"})
is composed of $M$ microstrips transmission lines that are evenly
spaced. Therefore, the number of metamaterial elements for a given DMA
is given by $N = M\times L$.

Each waveguide is connected to a [RF]{acronym-label="RF"
acronym-form="singular+full"} chain in a one-to-one relationship with
the number of microstrips. The signal received by a given RF chain is
therefore a combination of the signals received by the $L$ elements from
the considered waveguide, the same applies to transmission.

These RF chains are connected to a digital baseband unit, which operates
as a precoder in the transmission scenario and as a decoder in the
reception scenario. This digital unit is responsible for combining or
recovering $N_s$ data streams.

The overall signal processing of a DMA therefore combines both digital
and analog processing. Part of the analog processing arises from signal
propagation within the waveguide and is consequently fixed by the choice
of the waveguide. In contrast, the digital baseband unit and the weights
of the metamaterial elements constitute tunable parameters that can be
adjusted to steer the beam in a given direction. Following sections will
focus on the joint optimization of these parameters in specific
scenarios.

#### Alternative Architectures

The conventional architecture described above, with its one-to-one
mapping between RF chains and microstrips, serves as the primary
reference throughout this thesis. For completeness, several alternative
DMA architectures have been investigated in the literature. In
particular, a promising fully connected DMA-based architecture was
proposed in [@FullyConnected]. This architecture introduces a novel
approach for reducing the number of RF chains by combining the limited
RF chains into composite signals through an analog precoding unit
composed of phase shifters. As a result, the number of RF chains does
not automatically scale with the number of microstrips. Although the
performance of the proposed architecture is slightly inferior to that of
the conventional DMA architecture, it demonstrates superior energy
efficiency, making it an attractive alternative in power-constrained
scenarios.

### Electromagnetic Modeling of a DMA

Having established in the previous chapter the studied architecture, one
now needs to characterize its electromagnetic behavior in order to
predict and control the radiated field.A DMA is essentially an array of
metamaterial elements. The overall radiating behavior of a DMA is the
sum of the radiations of its constituent metaelements. To model a DMA,
one should first model the radiation of a single metaelement. This
section first models a single element radiation behavior, then derives
the far-field model for a unidimensional array and then focuses on the
Lorentzian response of the elements. All the derivation are done in a
transmission scenario. In reception, DMA acts in an equivalent way by
combining the signals received by each elements and transmit them in the
waveguide.

#### Single Element Radiation

Each cELc metamaterial element is assumed to be small compared to the
free-space wavelength $\lambda_0$. Its radiation pattern can be well
approximated by the field radiated from a magnetic dipole. Therefore,
following the work done in [@AnalysisOfElement], it will be modeled as a
magnetic dipole. Each dipole is assumed to be excited by the magnetic
component of the waveguide field, $\mathbf{H}(y_i)$, located at the same
position, $y_i$ (Fig.[4](#fig:H_elemnt){reference-type="ref"
reference="fig:H_elemnt"}).The magnetic field is considered to be
directed along the transverse direction with respect to the elements,
$\hat{\mathbf{z}}$.

<figure id="fig:H_elemnt" data-latex-placement="h">

<figcaption>Illustration of the excitation of metamaterial elements by
the feed wave</figcaption>
</figure>

The propagation of a magnetic field inside a lossy stripline is given by
the following equation: $$\begin{equation}
  \mathbf{H}(y_i) = e^{-y_i(\gamma + j\beta)} H_{0} \hat{\mathbf{z}}, \quad H_{0} =  \|\mathbf{H}(0) \|,
\end{equation}$$ where $\gamma$ and $\beta$ represent, respectively, the
the attenuation coefficient and the wavenumber of the strip. The local
waveguide field is assumed not to be influenced by the different
radiating elements.

For a simpler analysis, we assume the absence of losses or reflection,
the reference wave has therefore the dependence $$\begin{equation}
  \mathbf{H}(y_i) = e^{-j\beta y_i} H_{0} \hat{\mathbf{z}}.
\end{equation}$$

The induced magnetic moment, $\mathbf{m}_i$, is related to the local
waveguide field, $\mathbf{H}(y_i)$, via a frequency-dependent
polarizability, $q_m(\omega)$, $$\begin{equation}
\mathbf{m}_i = q_{m,i}(\omega)\,\mathbf{H}(y_i).
\end{equation}$$

Since each metamaterial element is a resonant electrical circuit, close
to the resonant frequency, the polarizability is described by the
Lorentzian form, $$\begin{equation}
q_{m,i}(\omega) = \frac{F\omega^2}{\omega_0^2 - \omega^2 + j\Gamma\omega}, \label{alpha}
\end{equation}$$ where $F$, $\Gamma$ and $\omega_0$ are the oscillator
strength, damping factor and the resonance frequency, respectively. The
resonance frequency relates to the resonant $LC$ circuit as follows
$\omega_0 = 1/\sqrt{LC}$. The resonance behavior can therefore be tuned
by modifying the inductance and capacitance values of the metamaterial
element. Several tuning approaches may be considered, such as modifying
the metamaterial's geometry, altering the local environment or
integrating lumped elements into the tuning circuit. The ability to
control the resonant behavior of the metasurface antenna makes it
dynamic.

Since each metamaterial element is small compared to the free-space
wavelength, it radiates as an elementary magnetic dipole. The far-field
magnetic radiation pattern of the i-th element (in the coordinates
system presented at Fig.[5](#fig:Axis){reference-type="ref"
reference="fig:Axis"}) is therefore given by $$\begin{align}
        \mathbf{H}_{rad, i} &= j\frac{k}{\zeta}\frac{m_i}{4\pi |\mathbf{r}-\mathbf{r'}|} \sin(\theta) e^{-jk|\mathbf{r}-\mathbf{r'}|}\hat{\boldsymbol{\theta}}  \notag\\
        &= j\frac{k}{\zeta}\frac{q_{m,i}(\omega)}{4\pi |\mathbf{r}-\mathbf{r'}|} H_0e^{-jy_i\beta}e^{-jk|\mathbf{r}-\mathbf{r'}|}\sin(\theta)\hat{\boldsymbol{\theta}}
\end{align}$$ where $\mathbf{r'} = y_i \hat{\mathbf{y}}$ denotes the
position of the i-th element along the stripline, $\theta$ is the polar
angle measured from $\hat{\mathbf{z}}$, and $k$ and $\zeta$ are the
free-space wavenumber and wave impedance, respectively.

<figure id="fig:Axis" data-latex-placement="h">

<figcaption>System of coordinates for the far-field radiation
pattern</figcaption>
</figure>

#### Array Factor and Far-Field Pattern 

For a given stripline composed of $L$ linearly spaced elements, the
overall far-field radiation pattern is obtained by superposing the
fields sourced by all of the elements. $$\begin{align}
    \mathbf{H}_{rad} = \sum_{i=1}^L  \mathbf{H}_{rad, i}  &= 
    jH_0\frac{k}{4\pi\zeta} \sin(\theta) \sum_{i = 1}^L \frac{1}{|\mathbf{r}-y_i\hat{\mathbf{y}}|} q_{m,i}(\omega) e^{-j\beta y_i} e^{-jk|\mathbf{r}-y_i\hat{\mathbf{y}}|}\hat{\boldsymbol{\theta}}.
\end{align}$$ In far field with respect to the overall array
($r = \left | \mathbf{r} \right | \gg y_L$), $$\begin{align}
    \mathbf{H}_{rad}  &= 
    jH_0\frac{k}{4\pi\zeta} \frac{\sin(\theta)}{r} \sum_{i = 1}^L q_{m,i}(\omega) e^{-j\beta y_i} e^{-jk|\mathbf{r}-y_i\hat{\mathbf{y}}|}\hat{\boldsymbol{\theta}}.\label{Eq:Hfar}
\end{align}$$

The Fraunhofer approximation allows a separation to be made between the
radial and the angular dependence of the far-fields, $$\begin{align}
    \left | \mathbf{r}-y_i\hat{\mathbf{y}} \right | &= r\sqrt{1-2\frac{\mathbf{r}.y_i\hat{\mathbf{y}}}{r^2}} \simeq r\left( 1 - \frac{\mathbf{r}.y_i\hat{\mathbf{y}}}{r^2}\right) \notag \\ 
    &= r\left( 1 - \frac{y_i r \sin(\phi)\sin(\theta)}{r^2}\right) = r -y_i\sin(\phi)\sin(\theta) .
\end{align}$$

Applying this approximation to
([\[Eq:Hfar\]](#Eq:Hfar){reference-type="ref" reference="Eq:Hfar"})
leads to $$\begin{equation}
    \mathbf{H}_{rad}  = 
    jH_0\frac{k}{4\pi\zeta} \frac{\sin(\theta)}{r} e^{-jkr} \sum_{i = 1}^L q_{m,i}(\omega) e^{-j\beta y_i} e^{jky_i \sin\phi \sin \theta}\hat{\boldsymbol{\theta}}.
\end{equation}$$

The angular dependency is given by the array factor, $$\begin{equation}
    AF(\phi, \theta) = \sin \theta  \sum_{i=1}^L q_{m,i}(\omega) e^{-j\beta y_i} e^{jky_i \sin \phi \sin \theta} \label{eq:AF}.
\end{equation}$$

A typical function of a reconfigurable antenna is to produce a beam in
the far field with a desired direction ($\phi_0$, $\theta_0$). This beam
should be designed to be collimated, i.e., have a narrow angular spread,
to direct the signal as accurately as possible to the user location.

To form a collimated beam in the direction $\phi_0$, the weights must be
chosen such that the waves from each of the radiators are in phase and
interfere constructively in the chosen direction.

Such a beam is obtained with polarizabilities that compensate for the
propagation of the waveguide mode and then to add phase and amplitude
distribution to generate the directed the beam. Such weights are given
by $$\begin{equation}
    q^{ideal}_{m,i}(\omega) = e^{j\Psi_i} = e^{j\beta y_i}e^{-jk y_i \sin \phi_0 \sin \theta_0}. \label{Eq:Pol}
\end{equation}$$

Substituting these weights in ([\[eq:AF\]](#eq:AF){reference-type="ref"
reference="eq:AF"}), one obtains $$\begin{equation}
    AF^{ideal}(\phi, \theta) = \sin \theta  \sum_{i=1}^L  e^{jky_i( \sin \phi \sin \theta - \sin \phi_0 \sin \theta_0)}.
\end{equation}$$

The polarizabilities defined in
([\[Eq:Pol\]](#Eq:Pol){reference-type="ref" reference="Eq:Pol"}) require
full control over the transmission phase while maintaining a constant
amplitude. Standard metamaterial elements cannot achieve this behavior
because their phase and amplitude responses are inherently coupled
([\[alpha\]](#alpha){reference-type="ref" reference="alpha"}). The
following section introduces an approach to address this
interdependence.

#### The Lorentzian Constraint

The field radiated from an element has an amplitude and a phase
determined by the reference wave $\mathbf{H}_{ref}$ multiplied by the
polarizability. It also introduces an additional amplitude and phase
advance $\delta$ to the incident reference wave. From
([\[alpha\]](#alpha){reference-type="ref" reference="alpha"}),
[@AnalysisOfElement] derives, $$\begin{equation}
    |q_m| = \frac{F\omega}{\Gamma}\,|\cos\delta|, \label{eq:LorentzianConstraint}
\end{equation}$$ This relation can be considered as the defining design
equation for the metasurface antenna and will be an important constraint
to respect in the signal processing optimization. In fact, rather than
exercising independent control over the phase and amplitude of the
radiated wave, the constraint imposed by
([\[eq:LorentzianConstraint\]](#eq:LorentzianConstraint){reference-type="ref"
reference="eq:LorentzianConstraint"}) must be satisfied.

The frequency response of the metamaterial elements in
([\[alpha\]](#alpha){reference-type="ref" reference="alpha"}) is often
approximated in the literature to be *frequency flat*, ie
$q(f) \equiv q$ for each considered frequency. This narrowband
approximation facilitates the configuration and control of DMA elements
[@DMA_OFDM]. Several ways to deal with that constraint have been
envisaged. Through this work, *Lorentzian-constrained phase weights*
([@AnalysisOfElement], Sec. III.D) will be considered.

Beamforming that control over the phase generally provides a better beam
quality that what can be accomplished using an amplitude control. For a
metasurface antenna, however,
([\[eq:LorentzianConstraint\]](#eq:LorentzianConstraint){reference-type="ref"
reference="eq:LorentzianConstraint"}) links the phase and the amplitude.
If phase tuning of a metamaterial is implemented, the amplitude will
necessarily vary as function of the phase. Furthermore, a single
Lorentzian resonator phase is restricted to the range
$0\le \phi \le \pi$. For efficient beamforming, phase should vary over
the range $0\le \phi \le 2\pi$.

Geometrically, plotted in the complex plane
(Fig.[6](#fig:MappingLor){reference-type="ref"
reference="fig:MappingLor"}), ideal polarizability values
([\[Eq:Pol\]](#Eq:Pol){reference-type="ref" reference="Eq:Pol"}) lie on
a circle with unit radius and centered at the origin,
$q^{ideal} \in \mathcal{I}$ with $$\begin{equation}
     \mathcal{I} = \left \{q^{ideal} = e^{j\Psi_i}  : \Psi_i \in [0,2\pi)\right \}
\end{equation}$$ where
$\Psi_i = \beta y_i-k y_i \sin \phi_0 \sin \theta_0$.

In contrast, normalized by $F\omega/\Gamma$, the available range
$\mathcal{Q}$ for Lorentzian-constrained polarizability
([\[alpha\]](#alpha){reference-type="ref" reference="alpha"}) form a
circle with unit diameter and centered at $q_m = 0.5j$. The
normalization by $F\omega/\Gamma$ is such that the highest magnitude
weight value coincides with desired weights at $j$. The normalization
makes it easier to compare the DMA weights to conventional unit-norm
beamforming vectors and enables the mapping methods that will be
developed [@Hierarchical].

<figure id="fig:MappingLor" data-latex-placement="h">

<figcaption>Mapping between Lorentzian constrained weights (<span
class="math inline">𝒬</span>) and ideal weights (<span
class="math inline">ℐ</span>).</figcaption>
</figure>

A number of strategies could be followed to map the ideal
polarizabilities to a set of constrained polarizabilities. While none of
the the constrained distributions will lead to perfect beam formation,
it may be possible to optimize for certain metrics given the available
degrees of freedom. The simplest mapping from $\mathcal{I}$ to
$\mathcal{Q}$, is the weighting function $\frac{j + e^{j\Psi_i}}{2}$ as
represented in Fig.[6](#fig:MappingLor){reference-type="ref"
reference="fig:MappingLor"} (via the [gray]{style="color: gray"}
arrows). Mathematically, it means $$\begin{equation}
    \forall \Psi_i \in \mathcal{I}, \quad\frac{j + e^{j\Psi_i}}{2} \in \mathcal{Q}.
\end{equation}$$ It can easily be verified that this mapping verifies
$0 \le \angle q_{m,i} \le \pi$ and satisfies the contraint imposed by
([\[eq:LorentzianConstraint\]](#eq:LorentzianConstraint){reference-type="ref"
reference="eq:LorentzianConstraint"}).

Using this mapping, the array factor
([\[eq:AF\]](#eq:AF){reference-type="ref" reference="eq:AF"}) can be
reduced to $$\begin{align}
     AF(\phi,\theta) &= \sin \theta \sum_{i=1}^L \left( \frac{j + e^{j\Psi_i}}{2}\right) e^{-j\beta y_i} e^{jky_i \sin \phi \sin \theta} \notag \\
     &= \frac{\sin \theta}{2} \sum_{i=1}^L \left ( je^{-j\beta y_i} e^{jky_i \sin \phi \sin \theta} +  e^{j\beta y_i}e^{-jk y_i \sin \phi_0\sin \theta_0}e^{-j\beta y_i} e^{jky_i \sin \phi\sin \theta} \right) \notag \\
     &= \frac{\sin \theta}{2} \sum_{i=1}^L \left(je^{-j y_i (\beta -k\sin \phi \sin \theta)} + e^{-jk y_i (\sin \phi_0 \sin \theta_0 - \sin \phi \sin \theta)} \right) \label{Eq:AF_lor}
\end{align}$$ The array factor
([\[Eq:AF_lor\]](#Eq:AF_lor){reference-type="ref"
reference="Eq:AF_lor"}) is composed of two terms:

- the desired beam
  $e^{-jk y_i (\sin \phi_0 \sin \theta_0 - \sin \phi \sin \theta)}$ that
  points to the desired direction $(\phi_0,\theta_0)$,

- an additional beam $je^{-j y_i (\beta -k\sin \phi \sin \theta)}$ that
  does not depend on the target angle $(\phi_0,\theta_0)$. It creates a
  beam based purely on the natural propagation constant of the
  waveguide.

Since it has only one term that can give rise to an additional beam, it
can therefore be expected to have reasonably good performance. Plotted
in Fig.[7](#fig:BeamwithLor){reference-type="ref"
reference="fig:BeamwithLor"} in a specific setting, Lorentzian
constrained phase hologram seems to have an interesting
[HPBW]{acronym-label="HPBW" acronym-form="singular+full"} and sidelobe
level.

![Illustration of beam steering by a metasurface antenna with
Lorentzian-constrained phase control over the polarizabilities (Fig.6
from [@AnalysisOfElement])
](82df6146-edcb-4792-b3e4-c5a913fd6860/Images/Part1/beam_steer_lorentzian_phase.png){#fig:BeamwithLor
width="50%"}

The Lorentzian constraints and limited number of strips introduce a
trade-off between reduced system complexity and beamforming performance.
Instead of a simple mapping to map ideal and constrained polarizability,
as done in this section and through this work, optimization schemes can
be developed. They achieve optimization of DMA weights with additional
degree of freedom leading to a lower transmitted
power.[@lorentzianconstrained] provides algorithm which optimizes the
mapping yielding to higher flexibility to tackle the aforementioned
trade-off.

### Physical Layer Modeling of DMA-enhanced MIMO

Previous chapter studied the electromagnetic behavior of a DMA. To
formalize and optimize the wireless network, this behavior has to be
formalized in a system model. This section introduces the signal
processing modeling of a DMA-enhanced MIMO system. It first develops an
element-level algebraic model, then derives the global matrix model for
a DMA, and finally presents a point-to-point system model along with key
performance metrics.

#### Algebraic model for the radiation of a DMA

For a given stripline $m$, the incoming signal is given by
$\mathrm{x}_m$ (Fig.[8](#fig:Rad_m_i){reference-type="ref"
reference="fig:Rad_m_i"}). This stripline is composed of $L$
metaelements equally spaced by $\Delta$. As developed in the previous
section, part of the processing in a DMA is performed in an analog
fashion as the signal travels along the waveguide until it reaches a
given element, which then radiates part of the signal. The signal
radiated by element $l$ from stripline $m$ is given by
$$\begin{equation}
    \mathrm{x}_{{\scriptscriptstyle\mathrm{DMA}}_{m,l}}
      = \mathrm{x}_m\, \textcolor{teal}{e^{-l\Delta(\gamma_m + j\beta_m)}}
        \textcolor{purple}{\frac{j + e^{j\Psi_{m,l}}}{2}}
      = \mathrm{x}_m\, \textcolor{teal}{g_{m,l}}\, \textcolor{purple}{q_{m,l}},
    \label{eq:radiated_signal}
\end{equation}$$ where $g_{m,l}$ and $q_{m,l}$ encode the propagation
along stripline $m$ up to element $l$ and the weight of element $l$,
respectively.

<figure id="fig:Rad_m_i" data-latex-placement="h">

<figcaption>Single stripline of a DMA. The input signal <span
class="math inline">x<sub><em>m</em></sub></span> propagates along
stripline <span class="math inline"><em>m</em></span> and is radiated by
element <span class="math inline"><em>l</em></span> at position <span
class="math inline"><em>l</em><em>Δ</em></span>, producing the signal
<span
class="math inline">x<sub>DMA<sub><em>m</em>, <em>l</em></sub></sub></span>.</figcaption>
</figure>

The signal radiated by the whole stripline is given in a vector form by,
$$\begin{equation}
    \mathbf{x}_{{\scriptscriptstyle\mathrm{DMA}}_{m}} \in \mathbb{C}^L
      =  \begin{bmatrix} g_{m,1}&0&\ldots& 0 \\
      0&g_{m,2}&\ldots& 0\\
      \vdots & \vdots &\ddots &\vdots
      \\ 0& 0&\ldots& g_{m,L}  \end{bmatrix}
    \begin{bmatrix} q_{m,1} \\ q_{m,2} \\\vdots \\ q_{m,L} \end{bmatrix}\mathrm{x}_m = \operatorname{diag}{(\mathbf{g}_m)} \mathbf{q}_m \mathrm{x}_m,
    \label{eq:radiated_signal}
\end{equation}$$ where $\mathbf{g}_m, \mathbf{q}_m \in \mathbb{C}^L$
encode the propagation along stripline $m$ and the elements weights,
respectively.

For a DMA with $M$ striplines and that has a total of $N = ML$ elements
[@SeraphinULDL], its attenuation coefficient of all the elements can be
conveniently collected in a diagonal matrix
$\mathbf{G} \in \mathbb{C}^{N\times N}$, $$\begin{equation}
    [\mathbf{G}]_{(m-1)N + l, (m-1)N + l} = g_{m,l}, \quad m\in [1,\ldots, M], l\in [1,\ldots, L].
\end{equation}$$ In compact notation, it can be written as
$$\begin{equation}
    \mathbf{G} = \operatorname{diag}{([\mathbf{g}_1^T, \mathbf{g}_2^T,\ldots, \mathbf{g}_M^T]^T)}.
\end{equation}$$ And, their configurable weights can be arranged in a
block diagonal matrix $\mathbf{Q} \in \mathbb{C}^{N \times M}$ as
follows $$\begin{equation}
    \left[\mathbf{Q}\right]_{m,n} =
    \begin{cases}
        q_{m,l} & \text{if } (m-1)L+1 \leq l \leq mL, \\
        0       & \text{otherwise},
    \end{cases}
\end{equation}$$ The signal radiated by this whole DMA is therefore
given by $$\begin{equation}
     \mathbf{x}_{\scriptscriptstyle\mathrm{DMA}} \in \mathbb{C}^N = \mathbf{G}\mathbf{Q}\mathbf{x},
\end{equation}$$ where
$\mathbf{x} \in \mathbb{C}^M = {[\mathrm{x}_1, \ldots, \mathrm{x}_M]}^T$.

#### Modeling of a complete p2p communication scheme

In this section, one wants to model a complete communication scheme that
involves DMAs at both the transmitter and receiver. Variables with
subscript $t$, $r$ indicates the transmitter side and receiver side,
respectively.

##### Transmitter side

The transmitter uses a power $P$ to send $N_s = \min(M_t, N_r)$ data
streams $\mathbf{d} \in \mathbb{C}^{N_s}$. The data streams are assumed
to be independent and have covariance of
$\mathbb{E}[\mathbf{d}\mathbf{d}^H] = \mathbf{I}_{N_s}$. These raw
signals need to be precoded by a digital precoder
$\mathbf{F} \in \mathbb{C}^{M_t\times N_s}$ to form the transmitted
symbol $\mathbf{x} \in \mathbb{C}^{M_t} = \mathbf{F}\mathbf{d}$
(Fig.[9](#fig:DMA_transmission){reference-type="ref"
reference="fig:DMA_transmission"}).

The transmitted signal $\mathbf{x}_{\scriptscriptstyle\mathrm{DMA}}$ is
therefore given by $$\begin{equation}
      \mathbf{x}_{\scriptscriptstyle\mathrm{DMA}} \in \mathbb{C}^{N_t} = \mathbf{G}_t\mathbf{Q}_t\mathbf{F}\mathbf{d}.
\end{equation}$$ where
$\mathbf{G}_t \in \mathbb{C}^{N_t\times N_t},\mathbf{Q}_t \in \mathbb{C}^{N_t \times M_t}$
are attenuation and configurable weights matrix at the transmitter side.

<figure id="fig:DMA_transmission" data-latex-placement="h">

<figcaption>DMA at the transmitter. The DMA is fed by the data streams
<span class="math inline"><strong>d</strong></span> to produce the
transmitted signal <span
class="math inline"><strong>x</strong><sub>DMA</sub></span>.</figcaption>
</figure>

##### Propagation

As the signal propagates over a distance $D$, it undergoes physical
transformations such as path-loss attenuation, multipath fading, and
shadowing due to environmental obstacles These environmental
interactions are collectively modeled by the channel matrix
$\mathbf{H} \in \mathbb{C}^{N_r \times N_t}$.

In addition to these channel effects, the signal is corrupted by an
additive noise component $\mathbf{z} \in \mathbb{C}^{N_r}$. This is
typically modeled as [AWGN]{acronym-label="AWGN"
acronym-form="singular+full"} with zero mean and variance $\sigma^2$.

The resulting signal received at the destination, denoted as
$\mathbf{y}_{\scriptscriptstyle\mathrm{DMA}} \in \mathbb{C}^{N_r}$, is
defined by the following linear model:

$$\begin{equation}
    \mathbf{y}_{\scriptscriptstyle\mathrm{DMA}} \in \mathbb{C}^{N_r} = \mathbf{H}\mathbf{x}_{\scriptscriptstyle\mathrm{DMA}} + \mathbf{z}.
\end{equation}$$

##### Receiver side

Upon reception, each DMA element collects the incident signal
$\mathbf{y}_{\scriptscriptstyle\mathrm{DMA}}$, applies its configurable
weight, and routes the result through the attenuating waveguide to its
associated [RF]{acronym-label="RF" acronym-form="singular+short"} chain
(Fig.[10](#fig:DMA_reception){reference-type="ref"
reference="fig:DMA_reception"}).

The received signal is therefore given by $$\begin{equation}
    \mathbf{y} \in \mathbb{C}^{M_r} = \mathbf{Q}_r^H\mathbf{G}_r^H \mathbf{y}_{\scriptscriptstyle\mathrm{DMA}}
\end{equation}$$ where
$\mathbf{G}_r \in \mathbb{C}^{N_r\times N_r},\mathbf{Q}_r \in \mathbb{C}^{N_r \times M_r}$are
attenuation and configurable weights matrix at the receiver side.

Then, the received signal must be decoded by a digital decoder
$\mathbf{W} \in \mathbb{C}^{M_r \times N_s}$ to be able to recover an
estimate of the data streams sent by the transmitter $$\begin{equation}
    \hat{\mathbf{d}} \in \mathbb{C}^{N_s}= \mathbf{W}^H \mathbf{y}.
\end{equation}$$

<figure id="fig:DMA_reception" data-latex-placement="h">

<figcaption>DMA at the receiver. The DMA is fed by an incoming signal
<span class="math inline"><strong>y</strong><sub>DMA</sub></span> to be
decoded and produce the data signal <span
class="math inline">$\hat{\mathbf{d}}$</span>.</figcaption>
</figure>

##### Overall communication scheme

Combining the transmitter, propagation, and receiver models derived in
the preceding sections, the overall point-to-point DMA-enhanced MIMO
system can be represented by the block diagram in
Fig.[11](#fig:block_diag){reference-type="ref"
reference="fig:block_diag"}.

<figure id="fig:block_diag" data-latex-placement="h">

<figcaption><span data-acronym-label="p2p"
data-acronym-form="singular+full">p2p</span> DMA-enhanced MIMO: System
model combining receiver, channel and transmitter side.</figcaption>
</figure>

The global communication can also be summarized mathematically through
the relation $$\begin{equation}
    \mathbf{\hat{d}} = \mathbf{W}^H \mathbf{Q}_r^H \mathbf{H}_r^H \mathbf{G} \mathbf{H}_t \mathbf{Q}_t \mathbf{F} \mathbf{d} + \mathbf{W}^H \mathbf{Q}_r^H \mathbf{H}_r^H \mathbf{z}.
\end{equation}$$

An interesting metric in a p2p system is the channel capacity. By
Shannon's theorem, capacity gives the maximum rate at which information
can be transmitted with arbitrarily low error probability [@BookFund].
In a p2p link, where a single transmitter serves a single receiver,
maximizing this quantity is the most natural objective,

$$\begin{equation}
R = \log_2 \left|
                \mathbf{I}_{N_s}
                + \frac{1}{\sigma^2}
                \!\left(\mathbf{W}^H \mathbf{Q}_r^H \mathbf{G}_r^H \mathbf{G}_r \mathbf{Q}_r\mathbf{W}\right)^{\!-1}
                \!\mathbf{W}^H \mathbf{Q}_r^H \mathbf{G}_r^H \mathbf{H} \mathbf{G}_t \mathbf{Q}_t \mathbf{F}
                \mathbf{F}^H \mathbf{Q}_t^{G} \mathbf{G}_t^{H}
                \mathbf{H}^{H} \mathbf{G}_r \mathbf{Q}_r\mathbf{W}
            \right|
\end{equation}$$

To achieve optimal performance, the precoder $\mathbf{F}$, combiner
$\mathbf{W}$ and the weights matrices $\mathbf{Q}_t$ and $\mathbf{Q}_r$
can be jointly optimized. A common optimization problem is to maximize
the system capacity while satisfying the transmit power constraint at
the base station and all configurable DMA weights are within the
Lorentzian region,

$$\begin{align}
    \max_{\mathbf{F},\mathbf{W},\mathbf{Q}_{t},\mathbf{Q}_r} \quad & R \\
    \text{s.t.} \quad
    & \mathrm{Tr}\left(\mathbf{G}_t \mathbf{Q}_t \mathbf{F}
                \mathbf{F}^H \mathbf{Q}_t^{H} \mathbf{G}_t^{H}\right) \leq P_{\max}, \\
    & \text{Entries of } \mathbf{Q}_t \in \mathcal{Q} \\
    & \text{Entries of } \mathbf{Q}_r \in \mathcal{Q},
\end{align}$$ where $\mathcal{Q}$ defines the Lorentzian region,
$$\begin{equation}
    \mathcal{Q} = \left\{ q = \frac{j + e^{j\Psi}}{2} : \Psi \in [0,2\pi)\right \}.
\end{equation}$$

This problem is not jointly convex in the optimization variables, making
it non-trivial to solve directly. Several works have studied this
problem under various settings and assumptions. Among the most promising
approaches is the alternating optimization scheme proposed
in [@SeraphinULDL], which addresses both uplink and downlink p2p
DMA-enhanced MIMO communication.

To situate DMA-based MIMO within the broader landscape of MIMO
architectures and quantify its practical advantages, next chapter
compares it against two well-established benchmarks: fully digital MIMO
and hybrid analog-digital MIMO, across hardware cost, power consumption,
and energy efficiency.

### Comparison of [DMA]{acronym-label="DMA" acronym-form="singular+short"}-Based [MIMO]{acronym-label="MIMO" acronym-form="singular+short"} with [FD]{acronym-label="FD" acronym-form="singular+full"} [MIMO]{acronym-label="MIMO" acronym-form="singular+short"} and Hybrid [MIMO]{acronym-label="MIMO" acronym-form="singular+short"}

This section compares DMA-based MIMO against two benchmark
architectures: [FD]{acronym-label="FD" acronym-form="singular+full"}
MIMO and hybrid MIMO. Each architecture is first briefly described,
followed by a structured comparison across several criteria, including
energy efficiency, hardware cost, and reconfigurability.

#### Benchmark Architectures

To ensure a fair comparison, this section introduces the two benchmark
architectures through their schematic representations and signal models.

##### [FD]{acronym-label="FD" acronym-form="singular+full"} MIMO

<figure id="fig:FD_arch" data-latex-placement="h">

<figcaption>Fully digital MIMO architecture - Transmitter</figcaption>
</figure>

Fully digital MIMO serves as the benchmark architecture for comparison.
At both the transmitter and receiver, all signal processing is carried
out entirely in the digital domain through digital precoding and
combining, respectively. FD MIMO employs a conventional metallic antenna
array in which each antenna element is connected to an individual
[RF]{acronym-label="RF" acronym-form="singular+short"} chain, directly
interfacing with the digital baseband unit.

For transmitting data streams $\mathbf{d} \in \mathbb{C}^{N_s}$, assumed
to be independent with covariance matrix
$\mathbb{E}[\mathbf{d}\mathbf{d}^H] = \mathbf{I}_{N_s}$, the estimated
received signal $\hat{\mathbf{d}} \in \mathbb{C}^{N_s}$ is expressed as
$$\begin{equation}
    \hat{\mathbf{d}} = \mathbf{W}^H\mathbf{H}\mathbf{F}\mathbf{d} + \mathbf{W}\mathbf{z},
\end{equation}$$ where:

- $N_s$, $N_t$, and $N_r$ denote the number of data streams, transmit
  antennas, and receive antennas, respectively;

- $\mathbf{H} \in \mathbb{C}^{N_r \times N_t}$ is the channel matrix;

- $\mathbf{F} \in \mathbb{C}^{N_t \times N_s}$ is the digital precoding
  matrix;

- $\mathbf{W} \in \mathbb{C}^{N_r \times N_s}$ is the digital combining
  (decoding) matrix;

- $\mathbf{z} \in \mathbb{C}^{N_r}$ is the additive complex white
  Gaussian noise vector with zero mean and covariance
  $\sigma^2 \mathbf{I}_{N_r}$.

The achievable Shannon capacity of the FD p2p MIMO architecture is given
by $$\begin{equation}
    R = \log_2 \left|
                \mathbf{I}_{N_s}
                + \frac{1}{\sigma^2}
                \left(\mathbf{W}^H\mathbf{W}\right)^{-1}
                \mathbf{W}^H\mathbf{H}\mathbf{F}
                \mathbf{F}^H\mathbf{H}^H\mathbf{W}
            \right|.
\end{equation}$$

To achieve optimal performance, the precoder $\mathbf{F}$ and combiner
$\mathbf{W}$ can be jointly optimized. A common optimization problem is
to maximize the system capacity while satisfying the transmit power
constraint at the base station. It is formulated as $$\label{Problem}
\begin{align}
    \max_{\mathbf{F},\mathbf{W}} \quad & R \\
    \text{s.t.} \quad
    & \mathrm{Tr}(\mathbf{F}\mathbf{F}^H) \leq P_{\max},
\end{align}$$ where $P_{\max}$ represents the maximum available transmit
power.

In practice, the optimal fully digital precoder is typically obtained
through [SVD]{acronym-label="SVD" acronym-form="singular+full"} of the
channel matrix, combined with water-filling power allocation across the
available spatial streams. The combiner is often chosen as the
corresponding matched filter or [MMSE]{acronym-label="MMSE"
acronym-form="singular+full"} receiver, depending on the performance
objective [@BookFund].

##### Hybrid MIMO

<figure id="fig:H_arch" data-latex-placement="h">

<figcaption>Fully connected hybrid MIMO - Transmitter</figcaption>
</figure>

Hybrid MIMO has been investigated as a means to reduce the number of
required [RF]{acronym-label="RF" acronym-form="singular+short"} chains
while preserving much of the performance offered by fully digital
architectures. In hybrid MIMO systems, signal processing is divided
between the digital baseband and analog RF domains. This partition
significantly lowers hardware complexity and power consumption by using
fewer RF chains than antennas. Several hybrid architectures have been
proposed in the literature. This work focuses on the fully connected
hybrid MIMO architecture [@Hybrid], illustrated in
Fig. [13](#fig:H_arch){reference-type="ref" reference="fig:H_arch"}.

To enable multi-stream communication, the transmitter is equipped with
$N_t^{RF}$ transmits chains such that $N_s \le N_t^{RF} \le N_t$. This
hardware architecture enables the transmitter to apply a
$N_t^{RF} \times N_s$ baseband precoder $\mathbf{F}_{BB}$ using its
$N_t^{RF}$ chains, followed by an $N_t \times N_t^{RF}$ transmit RF
precoder $\mathbf{F}_{RF}$ using analog circuitry.

The received signal is given by $$\begin{equation}
    \mathbf{y} \in \mathcal{C}^{N_r} = \mathbf{H}\mathbf{F}_{RF}\mathbf{F}_{BB}\mathbf{d} + \mathbf{z}.
\end{equation}$$

The receiver uses its $N_s \le N^{RF}_r \le N_r$ RF chains and analog
phase shifters to obtain the processed received signal
$$\begin{equation}
    \hat{\mathbf{d}} = \mathbf{W}_{BB}^H\mathbf{W}_{RF}^H\mathbf{H}\mathbf{F}_{RF}\mathbf{F}_{BB}\mathbf{d} + \mathbf{W}_{BB}^H\mathbf{W}_{RF}^H\mathbf{z},
\end{equation}$$ where $\mathbf{W}_{RF}$ is the $N_r \times N_r^{RF}$ RF
combining matrix and $\mathbf{W}_{BB}$ is the $N_r^{RF} \times N_s$
baseband combining matrix.

The channel capacity is given by $$\begin{equation}
    R = \log_2 \left|
                \mathbf{I}_{N_s}
                + \frac{1}{\sigma^2}
                \left(\mathbf{W}_{\!BB}^H \mathbf{W}_{\!RF}^H
                \mathbf{W}_{\!RF} \mathbf{W}_{\!BB}\right)^{\!-1}
                \mathbf{W}_{\!BB}^H \mathbf{W}_{\!RF}^H
                \mathbf{H}\,
                \mathbf{F}_{\!RF} \mathbf{F}_{\!BB}
                \mathbf{F}_{\!BB}^H \mathbf{F}_{\!RF}^H
                \mathbf{H}^{H}
                \mathbf{W}_{\!RF} \mathbf{W}_{\!BB}
            \right|
\end{equation}$$

In this architecture, system performance depends on the joint
optimization of:

- the digital precoder $\mathbf{F}_{BB}$,

- the analog precoder $\mathbf{F}_{RF}$,

- the analog combiner $\mathbf{W}_{RF}$,

- and the digital combiner $\mathbf{W}_{BB}$.

The corresponding optimization problem generally seeks to maximize
channel capacity while satisfying the transmit power constraint:
$$\begin{align}
    \max_{\mathbf{F}_{RF},\mathbf{F}_{BB},\mathbf{W}_{RF},\mathbf{W}_{BB}} \quad & R \\
    \text{s.t.} \quad
    & \mathrm{Tr}\left(\mathbf{F}_{RF}\mathbf{F}_{BB}\mathbf{F}_{BB}^H\mathbf{F}_{RF}^H\right) \leq P_{\max}, \\
    & |\left[\mathbf{F}_{RF}\right]_{i,j}| = \frac{1}{\sqrt{N_t}}, \quad \forall i,j, \\
    & |\left[\mathbf{W}_{RF}\right]_{i,j}| = \frac{1}{\sqrt{N_r}}, \quad \forall i,j.
\end{align}$$

The constant-modulus constraints on $\mathbf{F}_{RF}$ and
$\mathbf{W}_{RF}$ arise from the hardware implementation of analog phase
shifters, which can adjust only signal phases and not amplitudes. It
ensures that each column of $\mathbf{F}_{RF}$ and $\mathbf{W}_{RF}$ has
unit norm. Consequently, hybrid precoding design is significantly more
challenging than fully digital optimization due to these non-convex
hardware constraints.

#### Key Differences and Hardware Cost Comparison

The three considered MIMO architectures primarily differ in their
hardware complexity, number of required RF chains, analog processing
capabilities, and reconfigurability.

FD MIMO represents the conventional high-performance architecture in
which each antenna element is connected to its own dedicated RF chain.
Consequently, for an array with $N$ antennas, the system requires $N$ RF
chains. All beamforming and signal processing operations are performed
entirely in the digital domain, providing maximum flexibility and
optimal performance. However, this architecture suffers from substantial
hardware complexity, high power consumption, and elevated implementation
costs due to the large number of RF chains, mixers, ADCs/DACs, and
associated circuitry. Furthermore, since the antenna structure itself is
fixed, hardware-level reconfigurability is minimal.

Hybrid MIMO reduces hardware cost by employing significantly fewer RF
chains than antenna elements, such that $$\begin{equation*}
    N_{\mathrm{RF}} \ll N.
\end{equation*}$$ Signal processing is divided between digital baseband
precoding and analog beamforming using phase shifters and combiners.
This architecture provides a compromise between performance and hardware
efficiency, substantially lowering RF chain requirements while retaining
partial beamforming flexibility. Nevertheless, hybrid systems still
require complex analog hardware, particularly large networks of phase
shifters, which contribute to additional power consumption.
Reconfiguration is possible through phase shifter adjustments, but the
tuning speed is typically limited to the microsecond-to-millisecond
range, making real-time adaptation more challenging.

DMA-based MIMO introduces a fundamentally different paradigm by
performing analog processing directly in the wave domain through
dynamically tunable metasurface elements. Instead of assigning one RF
chain per antenna, a single RF chain can control an entire waveguide
containing many metamaterial elements. As a result, the total number of
RF chains is drastically reduced: $$\begin{equation*}
    M \ll N,
\end{equation*}$$ where $M$ is the number of waveguides. This
architecture significantly decreases hardware complexity and cost by
relying on low-cost tunable components such as varactors or PIN diodes.
In addition, DMA systems offer extremely fast reconfigurability, in the
nanosecond range, enabling near real-time beam adaptation. These
advantages make DMA-based MIMO particularly attractive for future
large-scale (mMIMO) and energy-efficient wireless systems.

In summary, FD MIMO maximizes performance but incurs the greatest
hardware expense, hybrid MIMO balances cost and performance, while
DMA-based MIMO achieves the most favorable trade-off for low-cost,
scalable, and rapidly reconfigurable massive MIMO deployments.

::: {#tab:placeholder}
  ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  ****Criterion****                  **FD MIMO**                                **Hybrid MIMO**                                                           **DMA-Based MIMO**
  ---------------------------------- ------------------------------------------ ------------------------------------------------------------------------- -------------------------------------------------------------
  **RF Chains**                      1 RF chain per antenna\                    Reduced number of RF chains\                                              1 RF chain per waveguide\
                                     ($N_{\mathrm{RF}} = N$)                    ($N_s \leq N_{\mathrm{RF}} \ll N$)                                        ($M \ll N$)

  **Signal\                          Fully digital processing                   Combined digital + analog processing                                      Wave-domain\
  Processing\                                                                                                                                             analog processing
  Domain**                                                                                                                                                

  **Analog\                          None                                       Phase shifters + combiners                                                Metamaterial elements (varactors, PIN diodes)
  Hardware**                                                                                                                                              

  **Hardware\                        Very high                                  Moderate                                                                  Low
  Complexity**                                                                                                                                            

  **Power\                           Highest (maximum RF chain count)           Intermediate (reduced RF chains but significant phase shifter overhead)   Lowest (minimal RF chains and low-power tunable components)
  Consumption**                                                                                                                                           

  **Reconfigurability Speed**        Limited                                    ${\sim}\,\mu\text{s}$--ms                                                 ${\sim}$ ns (real-time capable)

  **Scalability for Massive MIMO**   Limited by cost and power                  Moderate                                                                  Highly scalable

  **Implementation Cost**            Highest                                    Intermediate                                                              Lowest

  **Optimization**                   Easiest (SVD and water-filling)            Hard (non-convex constraints)                                             Hard (Lorentzian constraints)

  **Main\                            Optimal performance, maximum flexibility   Good trade-off between cost and performance                               Ultra-low hardware cost, fast adaptation, energy efficiency
  Advantages**                                                                                                                                            

  **Main\                            High cost, high energy consumption         Analog losses, slower tuning                                              Emerging technology, more complex electromagnetic design
  Drawbacks**                                                                                                                                             
  ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

  : Comparison of [DMA]{acronym-label="DMA"
  acronym-form="singular+short"}-Based [MIMO]{acronym-label="MIMO"
  acronym-form="singular+short"} with [FD]{acronym-label="FD"
  acronym-form="singular+full"} [MIMO]{acronym-label="MIMO"
  acronym-form="singular+short"} and Hybrid [MIMO]{acronym-label="MIMO"
  acronym-form="singular+short"}
:::

#### Power Consumption Model

A key difference between fully digital mind and the two orders
architecture is the number of RF chains. RF chains are costly components
that use a lot of energy . To deploy massive MIMO, all architecture have
been studied because of this eye and energy conception of the Fogli
digital one.

About reconfigurability, fully digital I created with fixed metallic
antenna meaning that after building antennas cannot be adapted anymore.
The architecture is fixed. Due to the presence of first shifter in my ,
they are considered as reconfigurable. For a given size shifter, it
needs milliseconds to change his phase while for DMA we can expect the
phase to be changed in micro.

A key performance metric in the comparison of MIMO architectures is the
total system power consumption. The analysis considered here is based on
the simplified power consumption model presented in [@energy], where the
power contribution of each functional hardware block is explicitly
accounted for. The total consumed power is expressed as
$$\begin{equation}
    P_{\text{total}} =
    P_{\text{bb}}
    +
    N_{\text{RF}}(2P_{\text{DAC}} + P_{\text{RF}})
    +
    P_a
    +
    N_{\text{ps}}P_{\text{ps}}
    +
    N_{\text{var}}P_{\text{var}},
\end{equation}$$ where:

::: center
  **Component**      **Description**                         **Typical Value at 10 GHz [@energy]**
  ------------------ --------------------------------------- ---------------------------------------
  $P_{\text{bb}}$    Baseband processing power consumption   40 mW
  $P_{\text{DAC}}$   Power consumption per DAC               11 mW
  $P_{\text{RF}}$    Power consumption per RF chain          40 mW
  $P_a$              Power amplifier consumption             Non-linear model
  $P_{\text{ps}}$    Power consumption per phase shifter     21.8 mW
  $P_{\text{var}}$   Power consumption per varactor          10 $\mu$W
:::

Here, $N_{\text{RF}}$, $N_{\text{ps}}$, and $N_{\text{var}}$ denote the
number of RF chains, phase shifters, and varactors, respectively.

A major distinguishing factor of fully digital MIMO is the requirement
of one RF chain per antenna element, leading to $$N_{\text{RF}} = N.$$
As a result, the RF-related power consumption terms scale directly with
the number of antennas, making FD MIMO the most power-intensive
architecture among the considered systems. The large number of DACs,
mixers, and RF chains significantly increases overall system energy
consumption.

Hybrid MIMO substantially reduces RF chain requirements:
$$N_s \leq N_{\text{RF}} \ll N.$$ However, this architecture introduces
a large number of analog phase shifters. Although hybrid architectures
consume less power than FD MIMO due to fewer RF chains, the analog
beamforming network still contributes considerable power consumption
through phase shifters.

DMA-based MIMO achieves the lowest power consumption due to two major
advantages. First, a drastically reduced number of RF chains
($M \ll N$). Second, the replacement of power-hungry phase shifters with
ultra-low-power varactors or PIN diodes.

Since varactors consume orders of magnitude less power than phase
shifters, DMA architectures provide substantial reductions in total
power consumption compared to both FD and hybrid MIMO. Therefore, from
an energy-efficiency perspective, DMA-based MIMO offers the most
favorable architecture for large-scale wireless communication systems
(mMIMO).

#### Energy efficiency comparison

[@energy] presents several scenarios in which DMA-based MIMO
significantly outperforms benchmark architectures in terms of energy
efficiency. This section summarizes and analyzes these comparative
results by evaluating the impact of key system parameters, including the
number of antennas per transmitter, the available power budget, and the
inter-antenna spacing.

The considered scenario is a generic multi-user cellular communication
system in which a base station (BS) simultaneously serves $K$ users. The
BS is equipped with $M$ transmitters, each composed of a pair of DACs,
one RF chain, and one power amplifier. Depending on the considered
architecture, each transmitter feeds either a single antenna element in
a fully digital (FD) MIMO system, a tunable phased array in a hybrid
MIMO system, or a single waveguide in a DMA-based MIMO system.

Regardless of the system topology, $N$ denotes the total number of
antennas or radiating elements, while $M$ represents the number of
transmitters or RF chains. In all considered scenarios, the $K$ served
users are equipped with single-antenna devices. This common framework
ensures a fair comparison among the different architectures while
emphasizing their respective differences in hardware complexity, power
consumption, and spectral efficiency.

<figure id="fig:placeholder" data-latex-placement="h">
<embed
src="82df6146-edcb-4792-b3e4-c5a913fd6860/Images/Part1/EE_Figure_3PDF.pdf"
style="width:65.0%" />
<figcaption>Caption</figcaption>
</figure>

<figure id="fig:placeholder" data-latex-placement="h">
<embed
src="82df6146-edcb-4792-b3e4-c5a913fd6860/Images/Part1/EE_Figure_4PDF.pdf"
style="width:65.0%" />
<figcaption>Caption</figcaption>
</figure>

<figure id="fig:placeholder" data-latex-placement="h">
<embed
src="82df6146-edcb-4792-b3e4-c5a913fd6860/Images/Part1/EE_Figure_5PDF.pdf"
style="width:65.0%" />
<figcaption>Caption</figcaption>
</figure>

# DMA-enhanced Cell-Free Massive MIMO

### Introduction

<figure id="fig:CellFree" data-latex-placement="h">
<img src="82df6146-edcb-4792-b3e4-c5a913fd6860/Images/DMA_CellFree.png"
style="width:65.0%" />
<figcaption>DMA-enhanced cell free MIMO architecture</figcaption>
</figure>

### System Model

The studied scenario is the uplink communication of a DMA-enhanced
cell-free MIMO system. The system consists of $A$
[APs]{acronym-label="AP" acronym-form="plural+short"} and $K$
[UEs]{acronym-label="UE" acronym-form="plural+short"}. Each AP is
equipped with a DMA composed of $M$ rows, with $L$ elements per row
(Fig. [18](#fig:DMA-AP){reference-type="ref" reference="fig:DMA-AP"}).
The UEs are single-antenna isotropic devices distributed across the
entire coverage area.

<figure id="fig:DMA-AP" data-latex-placement="h">
<img src="82df6146-edcb-4792-b3e4-c5a913fd6860/Images/DMA_AP.png"
style="width:50.0%" />
<figcaption>Architecture of a DMA-equipped AP</figcaption>
</figure>

$\text{UE}_k$ transmits a data stream $s_k \in \mathbb{C}$ with transmit
power $p_k$, subject to the maximum power constraint
$p_k \leq P_{k,\max}$.The data streams are collected into the vector
$\mathbf{s} = [s_1, \ldots, s_K]^T \in~\mathbb{C}^{K}$, which is assumed
to have mutually independent entries with unit variance, i.e.,
$\mathbb{E}[\mathbf{s}\mathbf{s}^H] = \mathbf{I}_K$\

#### System model of $\text{AP}_a$

The signal received at $\text{AP}_a$ is a weighted superposition of the
signals transmitted by all $K$ UEs, expressed as $$\begin{equation}
    \mathbf{y}_{\mathrm{received},a}
    = \sum_{k=1}^{K} \mathbf{h}_{ka} \sqrt{p_k}\, s_k + \mathbf{n}_a
    \in \mathbb{C}^{N},
\end{equation}$$ where $\mathbf{h}_{ka} \in \mathbb{C}^{N}$ denotes the
uplink channel vector between $\text{UE}_k$ and $\text{AP}_a$, and
$\mathbf{n}_a \in \mathbb{C}^{N} \sim \mathcal{CN}\!\left(\mathbf{0},\,\sigma^2\mathbf{I}_N\right)$
is the additive noise vector at $\text{AP}_a$, modelled as
[AWGN]{acronym-label="AWGN" acronym-form="singular+full"}.

The received signal then passes through the meta-elements and propagates
along a lossy waveguide. The output of the DMA at $\text{AP}_a$, denoted
$\mathbf{y}_a \in \mathbb{C}^{M}$, is given by $$\begin{align}
    \mathbf{y}_a
    &= \mathbf{Q}_a\mathbf{G}_a\,\mathbf{y}_{\mathrm{received},a} \\
   &= \mathbf{Q}_a\mathbf{G}_a
      \sum_{k=1}^{K} \mathbf{h}_{ka} \sqrt{p_k}\, s_k
      + \mathbf{Q}_a\mathbf{G}_a\,\mathbf{n}_a.
\end{align}$$ Here, $\mathbf{Q}_a \in \mathbb{C}^{M\times N}$ is the
meta-element weight matrix of $\text{AP}_a$, whose entries are defined
as $$\begin{equation}
    \left[\mathbf{Q}_a\right]_{m,n} =
    \begin{cases}
        q_{m,n} & \text{if } (m-1)L+1 \leq n \leq mL, \\
        0       & \text{otherwise},
    \end{cases}
\end{equation}$$ where each weight $q_{m,n}$ corresponds to a single
meta-element and is constrained to the Lorentzian set $$\begin{equation}
    q_{m,n} \in \mathcal{Q}
    = \left\{
        \frac{j + e^{j\theta_{m,n}}}{2} : \theta_{m,n} \in [0, 2\pi)
      \right\}. \label{Eq:Lor_Constr}
\end{equation}$$ Furthermore, $\mathbf{G}_a \in \mathbb{C}^{N\times N}$
is the diagonal waveguide propagation matrix of $\text{AP}_a$, whose
entries account for the attenuation and phase shift accumulated over a
uniform inter-element spacing $\Delta$: $$\begin{equation}
    \left[\mathbf{G}_a\right]_{i,j} =
    \begin{cases}
        \exp\!\left[
            \bigl(1 + ((i-1) \bmod L)\bigr)\,
            \Delta\,(\gamma - j\beta)
        \right] & \text{if } i = j, \\
        0 & \text{otherwise},
    \end{cases}
\end{equation}$$ where $\gamma$ and $\beta$ denote the attenuation
constant and the phase constant of the waveguide, respectively.

The structure of the matrices $\mathbf{Q}_a$ and $\mathbf{G}_a$ has been
developed to encode the information in a way that multiplication of
these matrices can be done.

#### Fully Centralized Processing

All the APs are connected via fronthaul connections to a
[CPU]{acronym-label="CPU" acronym-form="singular+full"} that has high
computational resources. In a fully centralized processing (Level 4 of
receiver cooperation), the $A$ APs send their received data signals
$\{ \mathbf{y}_a : a = 1, \ldots, A\}$ to the CPU with has perfect
knowledge of the [CSI]{acronym-label="CSI"
acronym-form="singular+full"}. In other words, the APs act as relays
that forward all signals to the CPU [@CellFree].

The received vector at the CPU $\mathbf{y} \in \mathbb{C}^{MA}$ is
therefore given by the stacking of $\{\mathbf{y}_a\}$ $$\begin{align}
        \mathbf{y} =
         \begin{bmatrix} \mathbf{y}_1 \\ \vdots \\ \mathbf{y}_A \end{bmatrix} &= 
          \begin{bmatrix}
            \mathbf{Q}_1\mathbf{G}_1 \left( \sum_{k=1}^K \mathbf{h}_{k1} \sqrt{p_k}s_k\right) + \mathbf{Q}_1\mathbf{G}_1\mathbf{n}_1 \\
            \vdots \\
            \mathbf{Q}_A\mathbf{G}_A \left( \sum_{k=1}^K \mathbf{h}_{kA} \sqrt{p_k}s_k\right) + \mathbf{Q}_A\mathbf{G}_A\mathbf{n}_A
         \end{bmatrix} \notag\\
         &= \sum_{k=1}^{K}
        \begin{bmatrix} \mathbf{Q}_1 \mathbf{G}_1 \mathbf{h}_{k1} \\ \vdots \\ \mathbf{Q}_A \mathbf{G}_A \mathbf{h}_{kA}\end{bmatrix}
        \sqrt{p_k}s_k + \begin{bmatrix}
                \mathbf{Q}_1 \mathbf{G}_1 & \cdots & 0 \\
                \vdots & \ddots & \vdots \\
                0 & \ldots & \mathbf{Q}_A \mathbf{G}_A
                \end{bmatrix}
        \begin{bmatrix} \mathbf{n}_1 \\ \vdots \\ \mathbf{n}_A \end{bmatrix}\notag \\
        &= \sum_{k=1}^{K}
         \begin{bmatrix}
                \mathbf{Q}_1 \mathbf{G}_1 & \cdots & 0 \\
                \vdots & \ddots & \vdots \\
                0 & \ldots & \mathbf{Q}_A \mathbf{G}_A
        \end{bmatrix}
        \begin{bmatrix} \mathbf{h}_{k1} \\ \vdots \\ \mathbf{h}_{kA}\end{bmatrix}
        \sqrt{p_k}s_k + \begin{bmatrix}
                \mathbf{Q}_1 \mathbf{G}_1 & \cdots & 0 \\
                \vdots & \ddots & \vdots \\
                0 & \ldots & \mathbf{Q}_A \mathbf{G}_A
                \end{bmatrix}
        \begin{bmatrix} \mathbf{n}_1 \\ \vdots \\ \mathbf{n}_A \end{bmatrix}. \label{Eq:L4_stack_complete}
\end{align}$$ For brevity,
[\[Eq:L4_stack_complete\]](#Eq:L4_stack_complete){reference-type="eqref"
reference="Eq:L4_stack_complete"} is equivalently expressed as
$$\begin{equation}
     \mathbf{y} = \sum_{k=1}^{K}
        \boldsymbol{\Pi}
        \mathbf{h}_k
        \sqrt{p_k}s_k +  \boldsymbol{\Pi}
        \mathbf{n},
\end{equation}$$ with

- $\mathbf{h}_k \in \mathbb{C}^{NA} = [\mathbf{h}_{k1}^T, \ldots, \mathbf{h}_{kA}^T]^T$
  is the combine channel vector for $\text{UE}_k$,

- $\mathbf{n} \in  \mathbb{C}^{NA} = [\mathbf{n}_{1}^T, \ldots, \mathbf{n}_{A}^T]^T$
  is the global noise vector,

- $\boldsymbol{\Pi} \in \mathbb{C}^{MA \times NA} = \operatorname{blkdiag}(\mathbf{Q}_1 \mathbf{G}_1, \ldots, \mathbf{Q}_A \mathbf{G}_A)$.

At the CPU, the objective is to recover the transmitted data streams. To
this end, a digital combiner
$\mathbf{V} \in \mathbb{C}^{MA\times K} = [\mathbf{v}_1, \ldots, \mathbf{v}_K]$
is applied to produce an estimate $\hat{\mathbf{s}}$ of the data vector
$\mathbf{s}$, $$\begin{align}
    \hat{\mathbf{s}} \in \mathbb{C}^{K} &=\begin{bmatrix} \hat{s}_1\\ \vdots \\ \hat{s}_A \end{bmatrix} = {\mathbf{V}}^H \begin{bmatrix} \mathbf{y}_1 \\ \vdots \\ \mathbf{y}_A \end{bmatrix}\notag \\
    &= \mathbf{V}^H
    \sum_{k=1}^{K} \boldsymbol{\Pi} \mathbf{h}_k \sqrt{p_k}s_k 
    + \mathbf{V}^H \boldsymbol{\Pi} \mathbf{n}.
\end{align}$$

Focusing on the estimate of the data stream transmitted by UE $k$,
$$\begin{align}
\hat{\mathbf{s}}_k = \mathbf{v}_k^H \mathbf{y}
&= \mathbf{v}_k^H \boldsymbol{\Pi}
\sum_{j=1}^{K} \mathbf{h}_j \sqrt{p_j}s_j 
+ \mathbf{v}_k^H \boldsymbol{\Pi} \mathbf{n} \\
&=
\underbrace{\mathbf{v}_k^H \boldsymbol{\Pi} \mathbf{h}_k \sqrt{p_k}s_k
\vphantom{\sum_{\substack{j=1 \\ j \neq k}}^K}}_{\text{Desired Signal}} +
\underbrace{\mathbf{v}_k^H \boldsymbol{\Pi}
\sum_{\substack{j=1 \\ j \neq k}}^K
\mathbf{h}_j \sqrt{p_j}s_j}_{\substack{\text{Inter-users} \\ \text{Interferences}}}+
\underbrace{\mathbf{v}_k^H \boldsymbol{\Pi} \mathbf{n}
\vphantom{\sum_{\substack{j=1 \\ j \neq k}}^K}}_{\text{Noise}}.
\end{align}$$

In multi-user systems, a key performance metric in this setting is the
[SINR]{acronym-label="SINR" acronym-form="singular+full"}, which
quantifies the ability of the system to recover the desired signal in
the presence of interference and noise. Reliable decoding is achievable
when the SINR exceeds a prescribed threshold.

The SINR is the ratio between the signal power and the sum of the noise
power and the power of the other data streams. It is often express in
dB. This metric is defined for the data stream $k$ as $$\begin{equation}
    \rm{SINR}_{k} = \frac{
        p_k {\left | \mathbf{v}_k^H \boldsymbol{\Pi} \mathbf{h}_k \right |}^2
    }{
        \sum_{\substack{j=1\\j\neq k}}^{K} p_j {\left | \mathbf{v}_k^H \boldsymbol{\Pi} \mathbf{h}_j \right |}^2
        + \sigma^2 \mathbf{v}_k^H \boldsymbol{\Pi} \boldsymbol{\Pi}^H \mathbf{v}_k
    }.
\end{equation}$$

#### Optimization problem : formulation

A wireless network can be optimized to achieve different objectives :
spectral efficiency, sumrate, energy efficency\... In this work, we
focus on the optimization of the fairness of the system.

$$\begin{align}
        \mathcal{P}(1): \max_{\{\mathbf{v}_k\},\, \{\mathbf{Q}_a\},  \{p_k\}} \quad & \min_{k \in \{1, \ldots, K\}} \quad \text{\rm{SINR}}_k \\
        \text{s.t.} \quad
        &     \rm{SINR}_{k} = \frac{
        p_k {\left | \mathbf{v}_k^H \boldsymbol{\Pi} \mathbf{h}_k \right |}^2
    }{
        \sum_{\substack{j=1\\j\neq k}}^{K} p_j {\left | \mathbf{v}_k^H \boldsymbol{\Pi} \mathbf{h}_j \right |}^2
        + \sigma^2 \mathbf{v}_k^H \boldsymbol{\Pi} \boldsymbol{\Pi}^H \mathbf{v}_k
    } \quad & \forall k \in \{1, \ldots, K\},\\
    & \boldsymbol{\Pi} = \operatorname{blkdiag}(\mathbf{Q}_1 \mathbf{G}_1, \ldots, \mathbf{Q}_A \mathbf{G}_A), \\
    & p_k \leq P_{k,\max} & \forall k \in \{1, \ldots, K\}, \\
    & \text{Entries of } \mathbf{Q}_a \text{ respects } (\ref{Eq:Lor_Constr}) & \forall a \in \{1, \ldots, A\}.
    \end{align}
    \label{OP:1}$$ This max-min problem can be reformulated as a
minimization problem by introducing an auxiliary variable $t$,
representing a lower bound on the SINR across all UEs. $$\begin{align}
        \mathcal{P}(2):\max_{\{\mathbf{v}_k\},\, \{\mathbf{Q}_a\},  \{p_k\}} \quad & t \\
        \text{s.t.} \quad 
        & t =  \min_{ k \in \{1, \ldots, K\}}\text{\rm{SINR}}_k, \\
        & t \geq 0, \\
        & \text{\rm{SINR}}_k \ge t  &\forall k \in \{1, \ldots, K\},\label{SINRL4} \\
    & p_k \leq P_{k,\max} & \forall k \in \{1, \ldots, K\}, \\
    & \text{Entries of } \mathbf{Q}_a \text{ respects } (\ref{Eq:Lor_Constr}) &\forall a \in \{1, \ldots, A\}.
    \end{align}
    \label{Op:OverallL4}$$

::: {#tab:placeholder}
+-------------+----------------------------------------+
| **Symbol**  | **Description**                        |
+:===========:+:======================================:+
| Network                                              |
+-------------+----------------------------------------+
| $K$         | Number of UEs                          |
+-------------+----------------------------------------+
| $A$         | Number of APs                          |
+-------------+----------------------------------------+
| DMA structure (per AP)                               |
+-------------+----------------------------------------+
| $M$         | Number of microstrips                  |
+-------------+----------------------------------------+
| $L$         | Number of elements per microstrip      |
+-------------+----------------------------------------+
| $N = ML$    | Total number of elements               |
+-------------+----------------------------------------+
| Propagation                                          |
+-------------+----------------------------------------+
| $\gamma$    | Attenuation coefficient of microstrips |
+-------------+----------------------------------------+
| $\beta$     | Wavenumber of microstrips              |
+-------------+----------------------------------------+
| Signal                                               |
+-------------+----------------------------------------+
| $\sigma^2$  | Noise power                            |
+-------------+----------------------------------------+
| $p_k$       | Transmit power of UE $k$               |
+-------------+----------------------------------------+

: DMA-enhanced cell free MIMO: System parameters
:::

### Optimization Framework {#sec:OPT}

#### Optimization of $\mathbf{V}$ for fixed $\{\mathbf{Q}_a\},  \{p_k\}$

This subsection focuses on the optimization of the digital combiner
$\mathbf{V} \in \mathbb{C}^{MA\times K} = [\mathbf{v}_1, \ldots, \mathbf{v}_K]$
for fixed power allocation $\{p_k\}$ and fixed DMA-weights
$\{\mathbf{Q}_a\}$. The objective is to derive a
[MMSE]{acronym-label="MMSE" acronym-form="singular+full"} combiner.
[Motivation of MMSE in book section 8.3.3]{style="color: red"}

By using the identity
$\left | \mathbf{v}_k^H \mathbf{a} \right |^2 =  \mathbf{v}_k^H \mathbf{a}\mathbf{a}^H \mathbf{v}_k$,
each squared-norm term becomes a quadratic form. Constraints
([\[SINRL4\]](#SINRL4){reference-type="ref" reference="SINRL4"})
$$\begin{equation}
 \text{\rm{SINR}}_k =\frac{
    p_k {\left | \mathbf{v}_k^H \mathbf{\Pi} \mathbf{h}_k \right |}^2
    }{
        \sum_{\substack{j=1\\j\neq k}}^{K} p_j {\left | \mathbf{v}_k^H \mathbf{\Pi} \mathbf{h}_j \right |}^2
        + \sigma^2 \mathbf{v}_k^H \mathbf{\Pi} \mathbf{\Pi}^H \mathbf{v}_k
    } \ge t,
\end{equation}$$ can be rewrited as $$\begin{equation}
     \frac{p_k \mathbf{v}_k^H \left(\mathbf{\Pi} \mathbf{h}_k \mathbf{h}_k^H \mathbf{\Pi}^H \right) \mathbf{v}_k}{\sum_{\substack{j=1\\j\neq k}}^{K}  p_j \mathbf{v}_k^H \left(\mathbf{\Pi} \mathbf{h}_j \mathbf{h}_j^H \mathbf{\Pi}^H \right) \mathbf{v}_k
        + \sigma^2 \mathbf{v}_k^H \mathbf{\Pi} \mathbf{\Pi}^H \mathbf{v}_k} \ge t.
\end{equation}$$ Factoring $\mathbf{v}_k^H(\cdot)\mathbf{v}_k$ across
all terms by distributivity of matrix multiplication: $$\begin{equation}
     \frac {\mathbf{v}_k^H  \left( p_k \mathbf{\Pi} \mathbf{h}_k \mathbf{h}_k^H \mathbf{\Pi}^H \right)\mathbf{v}_k }{ \mathbf{v}_k^H \left(\sum_{\substack{j=1\\j\neq k}}^{K}  p_j \mathbf{\Pi} \mathbf{h}_j \mathbf{h}_j^H \mathbf{\Pi}^H + \sigma^2 \mathbf{\Pi}\mathbf{\Pi}^H \right) \mathbf{v}_k  } \ge t. \label{Eq:OptV_frac}
\end{equation}$$ For notation conciseness, one can define a
[PD]{acronym-label="PD" acronym-form="singular+full"} matrix
$\mathbf{\Phi}_k$ as $$\begin{equation}
    \mathbf{\Phi}_k \triangleq \left(\sum_{\substack{j=1\\j\neq k}}^{K}  \underbrace{p_j \mathbf{\Pi} \mathbf{h}_j \mathbf{h}_j^H \mathbf{\Pi}^H}_{\succeq 0}\right)  + \underbrace{\sigma^2 \mathbf{\Pi}\mathbf{\Pi}^H}_{\succ 0} \succ 0.
\end{equation}$$ By introducing $\mathbf{\Phi}_k$ in
Eq.([\[Eq:OptV_frac\]](#Eq:OptV_frac){reference-type="ref"
reference="Eq:OptV_frac"}), one obtains $$\begin{equation}
     \text{\rm{SINR}}_k = \frac{\mathbf{v}_k^H \left( p_k \mathbf{\Pi} \mathbf{h}_k \mathbf{h}_k^H \mathbf{\Pi}^H \right)\mathbf{v}_k}{\mathbf{v}_k^H \mathbf{\Phi}_k \mathbf{v}_k} \ge t
\end{equation}$$ For the optimization of $\{ \mathbf{v}_k \}$ with fixed
$\{\mathbf{Q}_a\},  \{p_k\}$, the overall optimization problem
$\mathcal{P}(2)$ ([\[Op:OverallL4\]](#Op:OverallL4){reference-type="ref"
reference="Op:OverallL4"}) can be simplified in $$\begin{align}
        \mathcal{P}(2- 1):\max_{\{\mathbf{v}_k\}} \quad & t \\
        \text{s.t.} \quad 
        & t =  \min_{ k \in \{1, \ldots, K\}} \text{\rm{SINR}}_k, \\
        & t \geq 0, \\
        &  \frac{\mathbf{v}_k^H \left( p_k \mathbf{\Pi} \mathbf{h}_k \mathbf{h}_k^H \mathbf{\Pi}^H \right)\mathbf{v}_k}{\mathbf{v}_k^H \mathbf{\Phi}_k \mathbf{v}_k} \ge t \quad \quad \forall k \in \{1, \ldots, K\}
    \end{align}$$ Since $$\begin{equation}
    t = \min_{k}  \frac{\mathbf{v}_k^H \left( p_k \mathbf{\Pi} \mathbf{h}_k \mathbf{h}_k^H \mathbf{\Pi}^H \right)\mathbf{v}_k}{\mathbf{v}_k^H \mathbf{\Phi}_k \mathbf{v}_k},
\end{equation}$$ we have to solve $K$ independent problems
$$\begin{equation}
     \max_{\mathbf{v}_k}  \frac{\mathbf{v}_k^H \left( p_k \mathbf{\Pi} \mathbf{h}_k \mathbf{h}_k^H \mathbf{\Pi}^H \right)\mathbf{v}_k}{\mathbf{v}_k^H \mathbf{\Phi}_k \mathbf{v}_k} = \max_{\mathbf{v}_k} \frac{\left | \mathbf{v}_k^H \sqrt{p_k} \mathbf{\Pi} \mathbf{h}_k \right |^2}{\mathbf{v}_k^H \mathbf{\Phi}_k \mathbf{v}_k}.
\end{equation}$$

This type of expression is known as a *generalized Rayleigh quotient*
and can be maximized with respect to $\mathbf{v}_k$ following
[@CellFreeBook; @Lemma; @3.7], [Do I have to include the
proof?]{style="color: red"}

$$\begin{equation}
    \max_{\mathbf{v}_k} \frac{\left | \mathbf{v}_k^H \sqrt{p_k} \mathbf{\Pi} \mathbf{h}_k \right |^2}{\mathbf{v}_k^H \mathbf{\Phi}_k \mathbf{v}_k} = \left(\sqrt{p_k} \mathbf{\Pi} \mathbf{h}_k \right)^H {\mathbf{\Phi}_k}^{-1} \left(\sqrt{p_k} \mathbf{\Pi} \mathbf{h}_k \right),
\end{equation}$$ where the maximum is attained by either
$$\begin{equation}
         \mathbf{v}^{\star}_k = {\mathbf{\Phi}_k}^{-1} \left(\sqrt{p_k} \mathbf{\Pi} \mathbf{h}_k \right)
\end{equation}$$ or $$\begin{equation}
         \mathbf{v}^{\star}_k = \left( \left(\sqrt{p_k}\mathbf{\Pi} \mathbf{h}_k \right)\left(\sqrt{p_k} \mathbf{\Pi} \mathbf{h}_k \right)^H + \mathbf{\Phi}_k \right)^{-1}  \left(\sqrt{p_k}\mathbf{\Pi} \mathbf{h}_k \right) \label{Eq:MMSE}
\end{equation}$$ [Why is it MMSE?]{style="color: red"}

#### Optimization of $\{p_k\}$ for fixed $\{\mathbf{Q}_a\},\{\mathbf{v}_k\}$

This subsection addresses the optimization of the per-UE power
allocation $\{p_k\}$ for fixed digital combiner $\{\mathbf{v}_k\}$ and
fixed DMA-weights $\{\mathbf{Q}_a\}$.

To simplify notation, one defines the scalar quantities $\alpha_{kj}$
and $\eta_k$ as $$\begin{align}
    \alpha_{kj} &\triangleq \left |  \mathbf{v}_k^H\mathbf{\Pi} \mathbf{h}_j \right |^2 \quad &\forall j,k \in \{1, \ldots, K\} , \\
    \eta_k &\triangleq \sigma^2 \mathbf{v}_k^H\mathbf{\Pi}\mathbf{\Pi}^H\mathbf{v}_k &\forall k \in \{1, \ldots, K\}.
\end{align}$$ where $\alpha_{kj}$ represents the power gain from UE $j$
seen at combiner $k$, and $\eta_k$ is the effective noise power after
combining to recover $s_k$. The SINR constraint
([\[SINRL4\]](#SINRL4){reference-type="ref" reference="SINRL4"}) becomes
$\forall k$: $$\begin{equation}
 \text{ \rm{SINR}}_k =\frac{
    p_k {\left | \mathbf{v}_k^H \mathbf{\Pi} \mathbf{h}_k \right |}^2
    }{
        \sum_{\substack{j=1\\j\neq k}}^{K} p_j {\left | \mathbf{v}_k^H \mathbf{\Pi} \mathbf{h}_j \right |}^2
        + \sigma^2 \mathbf{v}_k^H \mathbf{\Pi} \mathbf{\Pi}^H \mathbf{v}_k
    }  = \frac{p_k \alpha_{kk}}{\sum_{\substack{j=1\\j\neq k}}^{K} p_j \alpha_{kj} + \eta_k} \ge t. \label{Eq:Optp}
\end{equation}$$ Assuming non-zero effective channel gain for each UE
($\forall k: \alpha_{kk} \neq 0$), rearranging the
Eq.([\[Eq:Optp\]](#Eq:Optp){reference-type="ref" reference="Eq:Optp"})
gives $$\begin{align}
        \alpha_{kk} p_k - t \sum_{\substack{j=1\\j\neq k}}^{K} p_j \alpha_{kj} &\ge t\eta_k, \notag \\
         p_k - t  \sum_{\substack{j=1\\j\neq k}}^{K} p_j \frac{\alpha_{kj}}{\alpha_{kk}}&\ge t \frac{\eta_k}{\alpha_{kk}}.
\end{align}$$

Stacking the $K$ rearranged constraints into a single matrix inequality
yields $$\begin{equation}
     \left( \mathbf{I}_K - t\mathbf{Z} \right)\mathbf{p} \ge t\boldsymbol{\eta},
\end{equation}$$ where $$\begin{align}
      &\mathbf{p} \triangleq [p_1,p_2,\ldots, p_K]^T, \\
      &\boldsymbol{\eta} \triangleq [\frac{\eta_1}{\alpha_{11}}, \frac{\eta_2}{\alpha_{22}}, \ldots, \frac{\eta_K}{\alpha_{KK}}]^T, \\
      & \text{and }\mathbf{Z} \in \mathbb{R_+}^{K\times K} : \left[\mathbf{Z}\right]_{k,j} =  \begin{cases}
        \frac{\alpha_{kj}}{\alpha_{kk}} & \text{if } k \neq j \\
        0 & \text{otherwise.}
    \end{cases} \label{Eq:Z_eta}
\end{align}$$ $\mathbf{Z}$ is a non-negative matrix with zero diagonal
entries, capturing the normalized inter-user interference

For the optimization of $\{p_k\}$ with fixed $\{\mathbf{Q}_a\}$and
$\mathbf{V}$, the overall optimization problem
$\mathcal{P}(2)$ ([\[Op:OverallL4\]](#Op:OverallL4){reference-type="ref"
reference="Op:OverallL4"}) can be simplified in $$\begin{align}
        \mathcal{P}(2- 2):\max_{\mathbf{p}} \quad & t \\
        \text{s.t.} \quad 
        & t =  \min_{ k \in \{1, \ldots, K\}} \text{\rm{SINR}}_k, \\
        & t \geq 0, \\
        &  \left( \mathbf{I}_K - t\mathbf{Z} \right)\mathbf{p} \ge t\boldsymbol{\eta}, \\
        & \mathbf{0}_K \le \mathbf{p} \le \mathbf{P}_{\max} =[P_{1,\max}, \ldots, P_{K,\max}]^T.
    \end{align}
    \label{OP:2-2}$$

An optimal solution to the problem
$\mathcal{P}(2-2)$ ([\[OP:2-2\]](#OP:2-2){reference-type="ref"
reference="OP:2-2"}) can be obtained by a bisection search over $t$
[@CellFreeBook]. Let denote $t^{opt}$ as the optimal objective value of
the problem. If we select $t > t^{opt}$, the problem will be infeasible.
On the other hand, if we select $t \le t^{opt}$, the problem is
feasible. Hence, we can a bisection search over $t$ to find $t^{opt}$.
At each iteration, we consider a candidate value $t^{\text{c}}$ and we
solve the feasibility problem : $$\begin{equation}
    \begin{aligned}
        \text{Find } \mathbf{p} \quad \text{such that} \quad
        &\left( \mathbf{I}_K - t^{\text{c}} \mathbf{Z} \right)\mathbf{p} \ge t^{\text{c}} \boldsymbol{\eta}, \\
        &\mathbf{0}_K \le \mathbf{p} \le \mathbf{P}_{\max}.
    \end{aligned}
\end{equation}$$

The feasibility of the system for a given $t^{\text{c}}$ is governed by
the spectral properties of $t^{\text{c}}\mathbf{Z}$. Specifically, by
the *Perron-Frobenius theorem*, since $\mathbf{Z}$ is a non-negative
matrix, it admits a non-negative dominant eigenvalue equal to its
spectral radius $\rho(\mathbf{Z})$. The system
$\left( \mathbf{I}_K - t^{\text{c}} \mathbf{Z} \right)\mathbf{p} \ge t^{\text{c}} \boldsymbol{\eta}$
admits a non-negative solution if and only if
$\rho(t^{\text{c}}\mathbf{Z}) = t^{\text{c}}\,\rho(\mathbf{Z}) < 1$,
i.e., $t^{\text{c}} < 1/\rho(\mathbf{Z})$. This provides an explicit
upper bound for the bisection search: $1/\rho(\mathbf{Z})$ [@Frobenius].

The feasibility problem seeks any power vector $\mathbf{p}$ satisfying
the given constraints. At the global optimum, all users must attain
equal SINR, since a user with strictly higher SINR than the rest could
have its power reduced without violating the constraints, which would
contradict optimality. To ensure a unique solution at each bisection
iteration, the feasibility problem can be reformulated as a convex
program that minimizes total transmit power subject to the same
constraints. This selects the most power-efficient feasible point while
preserving optimality [@CellFreeBook], $$\begin{equation}
    \begin{aligned}
        \min_{\mathbf{p}} \quad & \sum_{k=1}^K p_k \\
        \text{s.t.} \quad & \left( \mathbf{I}_K - t^{\text{c}} \mathbf{Z} \right)\mathbf{p} \ge t^{\text{c}} \boldsymbol{\eta}, \\
        & \mathbf{0}_K \le \mathbf{p} \le \mathbf{P}_{\max}.
    \end{aligned}
\end{equation}$$

#### Optimization of $\{ \mathbf{Q}_a \}$ for fixed $\{p_k\},  \{\mathbf{v}_k\}$ - [SDR]{acronym-label="SDR" acronym-form="singular+full"}

This subsection addresses the optimization of the DMA weights
$\{\mathbf{Q}_a\}$ for fixed power allocations $\{p_k\}$ and fixed
digital combiners $\{\mathbf{v}_k\}$. The method used in this section is
to reformulate the problem in a convex form, for which
[SDR]{acronym-label="SDR" acronym-form="singular+full"} is employed. The
proposed optimization scheme follows an alternating optimization
strategy, where each DMA weight matrix is optimized individually while
the others are held fixed. In the following, the DMA-weight that are
being optimized are denoted with a $\alpha$ subscript. We have to solve
$A$ independent problems, adapted from
$\mathcal{P}(2)$ ([\[Op:OverallL4\]](#Op:OverallL4){reference-type="ref"
reference="Op:OverallL4"}), $\forall \alpha \in [1,\ldots,A]$:
$$\begin{align}
        \mathcal{P}(2-3\alpha):\max_{\mathbf{Q}_\alpha} \quad & t \\
        \text{s.t.} \quad 
        & t =  \min_{ k \in \{1, \ldots, K\}}\text{\rm{SINR}}_{k,\alpha}, \\
        & t \geq 0, \\
        & \text{\rm{SINR}}_{k,\alpha} \ge t,  &\forall k \in \{1, \ldots, K\},\label{Eq:SINRL4_alpha} \\
        & \text{Entries of } \mathbf{Q}_\alpha \text{ respects } (\ref{Eq:Lor_Constr}),
    \end{align}
    \label{Op:alpha}$$ where $\text{\rm{SINR}}_{k,\alpha}$ denotes the
SINR of the user $k$ while $\mathbf{Q}_\alpha$ is the optimization
variable and $\mathbf{Q}_{a \neq \alpha}$ are fixed.

A key component of this optimization scheme is to ensure that all
entries of $\mathbf{Q}_\alpha$ do respect the Lorentzian-constraint
([\[Eq:Lor_Constr\]](#Eq:Lor_Constr){reference-type="ref"
reference="Eq:Lor_Constr"}), $$\begin{equation}
        [\mathbf{Q}_{\alpha}]_{m,n} = \begin{cases}
            \left\{\frac{j + e^{j\theta_{\alpha,m,n} }}{2} \;\middle|\; \theta_{\alpha,m,n}  \in [0, 2\pi [ \right\} & \text{if } (m-1)L+1 \leq n \leq mL, \\
            0 & \text{otherwise}.
        \end{cases}
\end{equation}$$ The matrix $\mathbf{Q}_\alpha$ can be decomposed in a
sum of a fixed matrix $\mathbf{B}$ and an optimizable matrix
$\mathbf{\Theta}_\alpha$, $$\begin{equation}
        2\mathbf{Q}_{\alpha} = \mathbf{B} + \boldsymbol{\Theta}_\alpha,\label{Eq:LorEasy}
\end{equation}$$ where $\mathbf{B}$ and $\mathbf{\Theta}_\alpha$ are
defined as $$\begin{equation}
        [\mathbf{B}]_{m,n} = \begin{cases}
            j & \text{if } (m-1)L+1 \leq n \leq mL \\
            0 & \text{otherwise,}
        \end{cases}
\end{equation}$$ and $$\begin{equation}
    [\mathbf{\Theta}_\alpha]_{m,n} = \begin{cases}
        e^{j\theta_{\alpha,m,n}} & \text{if } (m-1)L+1 \leq n \leq mL \\
        0 & \text{otherwise.}
    \end{cases}
\end{equation}$$

##### Reformulation of the SINR Constraint ([\[Eq:SINRL4_alpha\]](#Eq:SINRL4_alpha){reference-type="ref" reference="Eq:SINRL4_alpha"})

The SINR constraint is given by $$\begin{equation}
    \text{\rm{SINR}}_{k,\alpha} = \frac{
        p_k \left | \mathbf{v}_k^H \mathbf{\Pi} \mathbf{h}_k \right |^2
    }{
        \sum_{\substack{j=1\\j\neq k}}^{K} p_j \left | \mathbf{v}_k^H \mathbf{\Pi} \mathbf{h}_j \right |^2
        + \sigma^2 \mathbf{v}_k^H \mathbf{\Pi} \mathbf{\Pi}^H \mathbf{v}_k
    } \ge t. \label{Eq:SINRConv}
\end{equation}$$

[**Inner product reformulation**]{.underline}

To apply [SDR]{acronym-label="SDR" acronym-form="singular+short"}, the
terms in ([\[Eq:SINRConv\]](#Eq:SINRConv){reference-type="ref"
reference="Eq:SINRConv"}) must be separated into those that depend on
the optimisation variable $\boldsymbol{\Theta}_\alpha$ and those that do
not. To this end, the inner product
$\mathbf{v}_k^H\mathbf{\Pi}\mathbf{h}_j$ is expanded as

$$\begin{align}
    \mathbf{v}_k^H\mathbf{\Pi} \mathbf{h}_j
        &= \sum_{a=1}^A \mathbf{v}_{k,a}^H\mathbf{Q}_a \mathbf{G}_a \mathbf{h}_{j,a} \notag \\
        &= \frac{1}{2}\sum_{a=1}^A \mathbf{v}_{k,a}^H(\mathbf{B} + \boldsymbol{\Theta}_a)\mathbf{G}_a \mathbf{h}_{j,a}\notag \\
        &= \frac{1}{2}\mathbf{v}_{k,\alpha}^H(\mathbf{B} + \boldsymbol{\Theta}_\alpha)\mathbf{G}_\alpha \mathbf{h}_{j,\alpha}
           + \frac{1}{2}\sum_{\substack{a=1\\a\neq\alpha}}^A \mathbf{v}_{k,a}^H(\mathbf{B} + \boldsymbol{\Theta}_a)\mathbf{G}_a \mathbf{h}_{j,a} \notag \\
        &= \frac{1}{2}\mathbf{v}_{k,\alpha}^H \boldsymbol{\Theta}_\alpha \mathbf{G}_\alpha \mathbf{h}_{j,\alpha}
           + \frac{1}{2}
           \underbrace{
               \left(
                   \mathbf{v}_{k,\alpha}^H\mathbf{B}\mathbf{G}_\alpha \mathbf{h}_{j,\alpha}
                   + \sum_{\substack{a=1\\a\neq\alpha}}^A \mathbf{v}_{k,a}^H \mathbf{Q}_a \mathbf{G}_a \mathbf{h}_{j,a}
               \right)
           }_{\triangleq\; d_{k,\alpha,j}\; \text{(constant w.r.t.\ } \boldsymbol{\Theta}_\alpha\text{)}}. \label{Eq:vecProduct}
\end{align}$$

To facilitate the application of [SDR]{acronym-label="SDR"
acronym-form="singular+short"}, the variable
$\boldsymbol{\Theta}_\alpha$ must appear as the rightmost factor in
every matrix product. This is achieved by vectorising the problem:
letting $\mathbf{q}_\alpha, \mathbf{b} \in \mathbb{C}^{MN}$ denote the
vectors formed by stacking the rows of $\boldsymbol{\Theta}_\alpha$ and
$\mathbf{B}$, respectively, the Kronecker-product identity gives
$$\begin{equation}
    \mathbf{v}_{k,\alpha}^H \boldsymbol{\Theta}_\alpha \mathbf{G}_\alpha \mathbf{h}_{j,\alpha}
    = \underbrace{
        \left(\mathbf{v}_{k,\alpha}^H \otimes (\mathbf{G}_\alpha \mathbf{h}_{j,\alpha})^T\right)
      }_{\triangleq\;\mathbf{c}_{k,\alpha,j}\; \text{(constant w.r.t.\ } \boldsymbol{\Theta}_\alpha\text{)}}
      \mathbf{q}_\alpha,
\end{equation}$$ where $\otimes$ denotes the Kronecker product. For
notational compactness, the constant row vector
$\mathbf{c}_{k,a,j} \in \mathbb{C}^{1\times MN}$ and the constant scalar
$d_{k,\alpha,j} \in \mathbb{C}$ are defined as $$\begin{align}
    \mathbf{c}_{k,a,j} &\triangleq \mathbf{v}_{k,a}^H \otimes (\mathbf{G}_a \mathbf{h}_{j,a})^T, \label{Eq:def_cakj}\\
    d_{k,\alpha,j} &\triangleq \mathbf{v}_{k,\alpha}^H\mathbf{B}\mathbf{G}_\alpha \mathbf{h}_{j,\alpha}
        + \sum_{\substack{a=1\\a\neq\alpha}}^A \mathbf{v}_{k,a}^H \mathbf{Q}_a \mathbf{G}_a \mathbf{h}_{j,a} \notag\\
    &= \mathbf{c}_{k,\alpha,j}\,\mathbf{b}
        + \sum_{\substack{a=1\\a\neq\alpha}}^A \mathbf{c}_{k,a,j}\,(\mathbf{b} + \mathbf{q}_a).
\end{align}$$

[**Squared-norm expansion**]{.underline}

The SINR constraint
([\[Eq:SINRConv\]](#Eq:SINRConv){reference-type="ref"
reference="Eq:SINRConv"}) involves the squared norm
$\left | \mathbf{v}_k^H \mathbf{\Pi} \mathbf{h}_j \right |^2$.
Substituting the vectorised expression
([\[Eq:vecProduct\]](#Eq:vecProduct){reference-type="ref"
reference="Eq:vecProduct"}) yields $$\begin{align}
    \left | \mathbf{v}_k^H \mathbf{\Pi} \mathbf{h}_j \right |^2
        &= \frac{1}{4}\left | \mathbf{c}_{k,\alpha,j}\,\mathbf{q}_\alpha + d_{k,\alpha,j} \right |^2 \notag\\
        &= \frac{1}{4}\Bigl(
              \mathbf{q}_\alpha^H \mathbf{c}_{k,\alpha,j}^H \mathbf{c}_{k,\alpha,j}\,\mathbf{q}_\alpha
            + \mathbf{c}_{k,\alpha,j}\,\mathbf{q}_\alpha\, d_{k,\alpha,j}^*
            + \mathbf{q}_\alpha^H \mathbf{c}_{k,\alpha,j}^H d_{k,\alpha,j}
            + \left | d_{k,\alpha,j} \right |^2
           \Bigr). \label{Eq:normExpand}
\end{align}$$ The cross-terms in
([\[Eq:normExpand\]](#Eq:normExpand){reference-type="ref"
reference="Eq:normExpand"}) are linear in $\mathbf{q}_\alpha$, making
the expression non-convex. Convexity is recovered by augmenting
$\mathbf{q}_\alpha$ with a homogenising scalar, defining
$$\begin{equation}
    \bar{\mathbf{q}}_\alpha \triangleq
        \begin{bmatrix} \mathbf{q}_\alpha \\ 1 \end{bmatrix}
        \in \mathbb{C}^{MN+1},
\end{equation}$$ so that the squared norm admits the quadratic form
$$\begin{equation}
    \left | \mathbf{c}_{k,\alpha,j}\,\mathbf{q}_\alpha + d_{k,\alpha,j} \right |^2
        = \bar{\mathbf{q}}_\alpha^H\,\mathbf{C}_{k,\alpha,j}\,\bar{\mathbf{q}}_\alpha,
\end{equation}$$ where $$\begin{equation}
    \mathbf{C}_{k,\alpha,j} \triangleq
     \begin{bmatrix}
         \mathbf{c}_{k,\alpha,j}^H \mathbf{c}_{k,\alpha,j} & \mathbf{c}_{k,\alpha,j}^H d_{k,\alpha,j} \\
         d_{k,\alpha,j}^*\,\mathbf{c}_{k,\alpha,j} & \lvert d_{k,\alpha,j}\rvert^2
     \end{bmatrix}
     \in \mathbb{C}^{(MN+1)\times(MN+1)}. \label{Eq:Ckaj}
\end{equation}$$

[**Noise-term expansion**]{.underline}

Applying the same approach to the noise term in
([\[Eq:SINRConv\]](#Eq:SINRConv){reference-type="ref"
reference="Eq:SINRConv"}), one first isolates the dependence on
$\boldsymbol{\Theta}_\alpha$: $$\begin{align}
    \sigma^2 \mathbf{v}_{k}^H \mathbf{\Pi}\mathbf{\Pi}^H \mathbf{v}_k
        &= \sigma^2 \sum_{a=1}^A \mathbf{v}_{k,a}^H \mathbf{Q}_a \mathbf{G}_a \mathbf{G}_a^H \mathbf{Q}_a^H \mathbf{v}_{k,a} \notag\\
        &= \sigma^2\,\mathbf{v}_{k,\alpha}^H \mathbf{Q}_\alpha \mathbf{G}_\alpha \mathbf{G}_\alpha^H \mathbf{Q}_\alpha^H \mathbf{v}_{k,\alpha}
           + \sigma^2
           \underbrace{\sum_{\substack{a=1\\a\neq\alpha}}^A
               \mathbf{v}_{k,a}^H \mathbf{Q}_a \mathbf{G}_a \mathbf{G}_a^H \mathbf{Q}_a^H \mathbf{v}_{k,a}
           }_{\triangleq\;\tau^2_{k,\alpha}\;\text{(constant w.r.t.\ }\boldsymbol{\Theta}_\alpha\text{)}}.
           \label{Eq:Noise_convexe}
\end{align}$$ The Kronecker-product identity applied to the $\alpha$-th
term gives $$\begin{equation}
   \mathbf{v}_{k,\alpha}^H \mathbf{Q}_\alpha \mathbf{G}_\alpha
     = \frac{1}{2}\bigl(\mathbf{b} + \mathbf{q}_\alpha\bigr)^H
       \bigl(\mathbf{v}_{k,\alpha}^H \otimes \mathbf{G}_\alpha\bigr)^H.
\end{equation}$$ Substituting into
([\[Eq:Noise_convexe\]](#Eq:Noise_convexe){reference-type="ref"
reference="Eq:Noise_convexe"}) and absorbing $\tau^2_{k,\alpha}$ into
the augmented vector yields $$\begin{align}
    \sigma^2 \mathbf{v}_{k}^H \mathbf{\Pi}\mathbf{\Pi}^H \mathbf{v}_k
        &= \frac{\sigma^2}{4}\,\bar{\mathbf{q}}_\alpha^H\,\mathbf{D}_{k,\alpha}\,\bar{\mathbf{q}}_\alpha,
\end{align}$$ where $$\begin{equation}
    \mathbf{D}_{k,\alpha} \triangleq
    \begin{bmatrix}
        \mathbf{F}_{k,\alpha} & \mathbf{F}_{k,\alpha}\,\mathbf{b} \\
        \mathbf{b}^H \mathbf{F}_{k,\alpha} & \mathbf{b}^H \mathbf{F}_{k,\alpha}\,\mathbf{b} + 4\tau_{k,\alpha}^2
    \end{bmatrix},
    \qquad
    \mathbf{F}_{k,\alpha} \triangleq
        \bigl(\mathbf{v}_{k,\alpha}^H \otimes \mathbf{G}_\alpha\bigr)^H
        \bigl(\mathbf{v}_{k,\alpha}^H \otimes \mathbf{G}_\alpha\bigr). \label{Eq:Dka}
\end{equation}$$

[**Assembled convex SINR constraint**]{.underline}

Substituting the quadratic forms derived above into
([\[Eq:SINRConv\]](#Eq:SINRConv){reference-type="ref"
reference="Eq:SINRConv"}) and canceling the common factor of
$\tfrac{1}{4}$ gives $$\begin{align}
    \mathrm{SINR}_{k,\alpha}
        &= \frac{
            \frac{1}{4} p_k\,\bar{\mathbf{q}}_\alpha^H \mathbf{C}_{k,\alpha,k}\,\bar{\mathbf{q}}_\alpha
           }{
            \frac{1}{4}\sum_{\substack{j=1\\j\neq k}}^{K} p_j\,\bar{\mathbf{q}}_\alpha^H \mathbf{C}_{k,\alpha,j}\,\bar{\mathbf{q}}_\alpha
            + \frac{\sigma^2}{4}\,\bar{\mathbf{q}}_\alpha^H \mathbf{D}_{k,\alpha}\,\bar{\mathbf{q}}_\alpha
           } \notag\\[6pt]
        &= \frac{
            p_k\,\bar{\mathbf{q}}_\alpha^H \mathbf{C}_{k,\alpha,k}\,\bar{\mathbf{q}}_\alpha
           }{
            \sum_{\substack{j=1\\j\neq k}}^{K} p_j\,\bar{\mathbf{q}}_\alpha^H \mathbf{C}_{k,\alpha,j}\,\bar{\mathbf{q}}_\alpha
            + \sigma^2\,\bar{\mathbf{q}}_\alpha^H \mathbf{D}_{k,\alpha}\,\bar{\mathbf{q}}_\alpha
           }. \label{Eq:SINRbeforelift}
\end{align}$$

The constraint
([\[Eq:SINRbeforelift\]](#Eq:SINRbeforelift){reference-type="ref"
reference="Eq:SINRbeforelift"}) is bilinear in
$\bar{\mathbf{q}}_\alpha$, and is linearized by the standard
semidefinite lift $$\begin{equation}
    \tilde{\mathbf{Q}}_\alpha \triangleq \bar{\mathbf{q}}_\alpha\,\bar{\mathbf{q}}_\alpha^H
    \in \mathbb{C}^{(MN+1)\times(MN+1)}, \quad
    \tilde{\mathbf{Q}}_\alpha \succeq 0, \quad \mathrm{rank}(\tilde{\mathbf{Q}}_\alpha) = 1,
\end{equation}$$ under which every quadratic form
$\bar{\mathbf{q}}_\alpha^H \mathbf{X}\,\bar{\mathbf{q}}_\alpha = Tr\left \{\mathbf{X}\tilde{\mathbf{Q}}_\alpha\right \}$,
so ([\[Eq:SINRbeforelift\]](#Eq:SINRbeforelift){reference-type="ref"
reference="Eq:SINRbeforelift"}) becomes $$\begin{equation}
    \mathrm{SINR}_{k,\alpha} = \frac{
        p_k\,Tr\left \{\mathbf{C}_{k,\alpha,k}\,\tilde{\mathbf{Q}}_\alpha\right \}
    }{
        \sum_{\substack{j=1\\j\neq k}}^{K} p_j\,Tr\left \{\mathbf{C}_{k,\alpha,j}\,\tilde{\mathbf{Q}}_\alpha\right \}
        + \sigma^2\,Tr\left \{\mathbf{D}_{k,\alpha}\,\tilde{\mathbf{Q}}_\alpha\right \}
    }. \label{Eq:SINRLbeforered}
\end{equation}$$

[**Dimensionality reduction**]{.underline}

By construction, $\bar{\mathbf{q}}_\alpha \in \mathbb{C}^{MN+1}$ is
sparse: only $ML + 1$ of its $MN$ entries are non-zero. Consequently,
$\tilde{\mathbf{Q}}_\alpha$ contains only $ML+1$ degrees of freedom, and
optimising over the full $(MN+1)\times(MN+1)$ matrix incurs unnecessary
computational cost.

A selection matrix $\mathbf{E}_s \in \{0,1\}^{(ML+1)\times(MN+1)}$ is
introduced to project onto the non-zero subspace, with entries
$$\begin{equation}
    [\mathbf{E}_s]_{i,j} =
    \begin{cases}
        1 & \text{if } i = (m-1)L + l \text{ and } j = (m-1)(N+L)+l, \\
          & \quad m = 1,\ldots,M,\; l = 1,\ldots,L, \\
        1 & \text{if } i = ML+1 \text{ and } j = MN+1, \\
        0 & \text{otherwise.}
    \end{cases}
\end{equation}$$ The reduced dense vector and the corresponding lifted
matrix are then $$\begin{equation}
    \bar{\mathbf{q}}_\alpha^r \triangleq \mathbf{E}_s\,\bar{\mathbf{q}}_\alpha \in \mathbb{C}^{ML+1},
    \qquad
    \tilde{\mathbf{Q}}_\alpha^r \triangleq \bar{\mathbf{q}}_\alpha^r\,(\bar{\mathbf{q}}_\alpha^r)^H
                                  \in \mathbb{C}^{(ML+1)\times(ML+1)}.
\end{equation}$$ Expressing
([\[Eq:SINRLbeforered\]](#Eq:SINRLbeforered){reference-type="ref"
reference="Eq:SINRLbeforered"}) in the reduced space gives
$$\begin{equation}
     \rm{SINR}_{k,\alpha} = \frac{p_k  Tr\left \{\mathbf{C}^r_{k,\alpha,k} \tilde{\mathbf{Q}}^r_\alpha\right \}   }{
         \sum_{\substack{j=1\\j\neq k}} p_j Tr\left \{\mathbf{C}^r_{k,\alpha,j} \tilde{\mathbf{Q}}^r_\alpha\right \}  + \sigma^2   Tr\left \{\mathbf{D}^r_{k,\alpha} \tilde{\mathbf{Q}}^r_\alpha\right \}
         },
\end{equation}$$ where the reduced-dimension coefficient matrices are
obtained by: $$\begin{align}
    \mathbf{C}^r_{k,\alpha,j} &\triangleq \mathbf{E}_s\,\mathbf{C}_{k,\alpha,j}\,\mathbf{E}_s^T, \\
    \mathbf{D}^r_{k,\alpha}   &\triangleq \mathbf{E}_s\,\mathbf{D}_{k,\alpha}\,\mathbf{E}_s^T.
\end{align}$$

##### Optimization problem formulation

Applying the lifted variables derived above, the optimization problem
$\mathcal{P}(2\text{-}3\alpha)$
([\[Op:alpha\]](#Op:alpha){reference-type="ref" reference="Op:alpha"})
takes the lifted form $$\begin{align}
    \mathcal{P}(2\text{-}3\alpha^{\mathrm{lifted}}):\quad
    \max_{\tilde{\mathbf{Q}}^r_\alpha,\, t} \quad & t \\
    \text{s.t.} \quad
    & \mathrm{SINR}_{k,\alpha} \geq t, & \forall k \in \{1, \ldots, K\}, \\
    & t \geq 0, \\
    & \tilde{\mathbf{Q}}^r_\alpha \succeq 0, \\
    & \operatorname{rank}(\tilde{\mathbf{Q}}^r_\alpha) = 1, \\
    & [\tilde{\mathbf{Q}}^r_\alpha]_{ML+1,\, ML+1} = 1, \\
    & [\tilde{\mathbf{Q}}^r_\alpha]_{l,l} = 1, & \forall l \in \{1, \ldots, ML\}.
\end{align}
\label{Opt:lifted}$$ The constraint
$t = \min_{k}\,\mathrm{SINR}_{k,\alpha}$ has been replaced by the
equivalent set of per-user inequalities
$\mathrm{SINR}_{k,\alpha} \geq t$. The sole non-convex constraint is the
rank-one requirement. Dropping it yields the [SDR]{acronym-label="SDR"
acronym-form="singular+short"} formulation: $$\begin{align}
    \mathcal{P}(2\text{-}3\alpha^{\mathrm{SDR}}):\quad
    \max_{\tilde{\mathbf{Q}}^r_\alpha,\, t} \quad & t \\
    \text{s.t.} \quad
    & \mathrm{SINR}_{k,\alpha} \geq t, & \forall k \in \{1, \ldots, K\}, \label{Eq:ConstraintSINR} \\
    & t \geq 0, \\
    & \tilde{\mathbf{Q}}^r_\alpha \succeq 0, \\
    & [\tilde{\mathbf{Q}}^r_\alpha]_{ML+1,\, ML+1} = 1, \\
    & [\tilde{\mathbf{Q}}^r_\alpha]_{l,l} = 1, & \forall l \in \{1, \ldots, ML\}.
\end{align}
\label{Opt:SDR}$$

Constraint
([\[Eq:ConstraintSINR\]](#Eq:ConstraintSINR){reference-type="ref"
reference="Eq:ConstraintSINR"}) can be rewritten as $$\begin{align}
    &p_k\,Tr\left \{\mathbf{C}^r_{k,\alpha,k}\,\tilde{\mathbf{Q}}^r_\alpha\right \}
    \geq t \left(
        \sum_{\substack{j=1\\j\neq k}}^{K} p_j\,Tr\left \{\mathbf{C}^r_{k,\alpha,j}\,\tilde{\mathbf{Q}}^r_\alpha\right \}
        + \sigma^2\,Tr\left \{\mathbf{D}^r_{k,\alpha}\,\tilde{\mathbf{Q}}^r_\alpha\right \}
    \right), \notag\\[4pt]
    &Tr\left \{
        \left(
            p_k\,\mathbf{C}^r_{k,\alpha,k}
            - t\sum_{\substack{j=1\\j\neq k}}^{K} p_j\,\mathbf{C}^r_{k,\alpha,j}
            - t\sigma^2\,\mathbf{D}^r_{k,\alpha}
        \right)\tilde{\mathbf{Q}}^r_\alpha
    \right \} \geq 0. \label{Eq:LinearisedSINR}
\end{align}$$ The constraint
([\[Eq:LinearisedSINR\]](#Eq:LinearisedSINR){reference-type="ref"
reference="Eq:LinearisedSINR"}) is bilinear in
($t$,$\tilde{\mathbf{Q}}^r_\alpha$) but linear in
$\tilde{\mathbf{Q}}^r_\alpha$ for fixed $t$. Hence we apply bisection on
$t$, for each $t^c$, we solve the SDR feasibility problem :

$$\begin{equation}
    \begin{aligned}
        &\text{find} && \tilde{\mathbf{Q}}^r_\alpha \\[6pt]
        &\text{s.t.} 
            && Tr\left \{
                \left(
                    p_k\,\mathbf{C}^r_{k,\alpha,k}
                    - t^c\!\sum_{\substack{j=1\\j\neq k}}^{K} p_j\,\mathbf{C}^r_{k,\alpha,j}
                    - t^c\sigma^2\,\mathbf{D}^r_{k,\alpha}
                \right)\tilde{\mathbf{Q}}^r_\alpha
            \right \} \geq 0, 
            && \forall k \in \{1, \ldots, K\} \\[4pt]
        & && \tilde{\mathbf{Q}}^r_\alpha \succeq 0, \\[4pt]
        & && [\tilde{\mathbf{Q}}^r_\alpha]_{l,l} = 1,  
            && \forall l \in \{1, \ldots, ML\}
    \end{aligned} \label{Eq:SDP_it}
\end{equation}$$

##### Recovery of a rank-one solution

The solution $\tilde{\mathbf{Q}}^{r,\star}_\alpha$ admits the
eigen-decomposition $$\begin{equation}
    \tilde{\mathbf{Q}}^{r,\star}_\alpha = \sum_{i=1}^{ML+1} \lambda_i\,\mathbf{u}_i\mathbf{u}_i^H,
    \qquad \lambda_1 \geq \lambda_2 \geq \cdots \geq 0,
\end{equation}$$ where $\lambda_i$ and $\mathbf{u}_i$ are the $i$-th
eigenvalue and corresponding eigenvector of
$\tilde{\mathbf{Q}}^{r,\star}_\alpha$, ordered by decreasing magnitude.

If the leading eigenvalue dominates, i.e. $\lambda_1/\lambda_2 \gg 1$,
the solution is effectively rank-one and is therefore also optimal for
$\mathcal{P}(2\text{-}3\alpha^{\mathrm{lifted}})$
([\[Opt:lifted\]](#Opt:lifted){reference-type="ref"
reference="Opt:lifted"}). The corresponding vector solution is extracted
as $$\begin{equation}
    \bar{\mathbf{q}}_\alpha^{r,\star} = \sqrt{\lambda_1}\,\mathbf{u}_1, \label{Eq:recoverrank1}
\end{equation}$$ and normalised so that its last entry equals unity:
$$\begin{equation}
    \bar{\mathbf{q}}_\alpha^{r,\star} \leftarrow
        \frac{\bar{\mathbf{q}}_\alpha^{r,\star}}{\bigl[\bar{\mathbf{q}}_\alpha^{r,\star}\bigr]_{ML+1}}.
\end{equation}$$

If the rank-one condition is not satisfied, a rank-one approximation is
recovered via Gaussian randomisation `\cite{}`{=latex}. One draws $R$
independent candidates $$\begin{equation}
    \bar{\mathbf{q}}_\alpha^{r,(i)} = \bigl(\tilde{\mathbf{Q}}^{r,\star}_\alpha\bigr)^{1/2} \mathbf{r}^{(i)},
    \qquad \mathbf{r}^{(i)} \sim \mathcal{CN}(\mathbf{0},\,\mathbf{I}_{ML+1}),
    \quad i = 1,\ldots,R, \label{Eq:Gaussian}
\end{equation}$$ each of which is projected onto the unit-modulus
constraint and normalised by its last entry. The candidate that
maximises the worst-case SINR is retained: $$\begin{equation}
    \bar{\mathbf{q}}_\alpha^{r,\star} = \operatorname*{arg\,max}_{i}\; \min_{k}\;
        \mathrm{SINR}_{k,\alpha}\!\left(\bar{\mathbf{q}}_\alpha^{r,(i)}\right).
\end{equation}$$

##### Recovery of the DMA weight matrix

Given the optimal reduced vector $\bar{\mathbf{q}}_\alpha^{r,\star}$,
the DMA weight matrix $\mathbf{Q}^\star_\alpha$ is recovered through the
following chain of transformations. First, the full-dimensional vector
is restored by the adjoint of the selection matrix: $$\begin{equation}
    \bar{\mathbf{q}}^\star_\alpha = \mathbf{E}_s^T\,\bar{\mathbf{q}}_\alpha^{r,\star}.
\end{equation}$$ The homogenising entry is then dropped to obtain the
optimised weight vector, $$\begin{equation}
    \mathbf{q}^\star_\alpha = \bigl[\bar{\mathbf{q}}^\star_\alpha\bigr]_{1:MN},
\end{equation}$$ from which the row-averaged DMA response is formed:
$$\begin{equation}
    \boldsymbol{\phi}^\star_\alpha = \tfrac{1}{2}\mathbf{b} + \tfrac{1}{2}\mathbf{q}^\star_\alpha.
\end{equation}$$ Finally, $\boldsymbol{\phi}^\star_\alpha$ is reshaped
into the $M \times N$ weight matrix by stacking its length-$N$ blocks as
rows: $$\begin{equation}
    \mathbf{Q}^\star_\alpha =
        \begin{bmatrix}
            \bigl[\boldsymbol{\phi}^\star_\alpha\bigr]_{1:N}^T \\
            \bigl[\boldsymbol{\phi}^\star_\alpha\bigr]_{N+1:2N}^T \\
            \vdots \\
            \bigl[\boldsymbol{\phi}^\star_\alpha\bigr]_{(M-1)N+1:MN}^T
        \end{bmatrix}. \label{Eq:RecoverQ}
\end{equation}$$

#### Optimization of $\{ \mathbf{Q}_a \}$ for fixed $\{p_k\},  \{\mathbf{v}_k\}$ - Gradient Ascent

The SDP-based approach presented in the previous section rests on
rigorous mathematical foundations, but carries two significant
drawbacks: high computational complexity and no guarantee of global
optimality after relaxation. These limitations motivate an alternative
approach based on gradient descent for the optimization of
$\{\mathbf{Q}_a\}$, with $\{p_k\}$ and $\{\mathbf{v}_k\}$ held fixed.

Since the DMA weight of element $(m,l)$ at AP $\alpha$ is fully
determined by the phase $\theta_{\alpha,m,l}$ via the Lorentzian
constraint ([\[Eq:Lor_Constr\]](#Eq:Lor_Constr){reference-type="ref"
reference="Eq:Lor_Constr"}), all $ML$ phases of AP $\alpha$ can be
collected into the vector $$\begin{equation}
    \boldsymbol{\theta}_{\alpha} \in [0, 2\pi)^{ML}, \qquad
    \boldsymbol{\theta}_{\alpha} =
        [\theta_{\alpha,1,1},\ldots,\theta_{\alpha,1,L},\,
         \theta_{\alpha,2,1},\ldots,\theta_{\alpha,M,L}]^T.
\end{equation}$$ The weight matrix is then a function of these phases,
$\mathbf{Q}_{\alpha} = \mathbf{Q}_{\alpha}(\boldsymbol{\theta}_{\alpha})$,
and since the optimisation alternates over one AP at a time, the
composite response matrix depends $\mathbf{\Pi}$ only on the phases of
the AP currently being optimised:
$\mathbf{\Pi} = \mathbf{\Pi}(\boldsymbol{\theta}_{\alpha})$. The SINR is
therefore also a function of $\boldsymbol{\theta}_{\alpha}$:
$$\begin{equation}
    \mathrm{SINR}_{k,\alpha}(\boldsymbol{\theta}_{\alpha}) = \frac{
        p_k\,\left | \mathbf{v}_k^H \mathbf{\Pi}(\boldsymbol{\theta}_{\alpha})\,\mathbf{h}_k \right |^2
    }{
        \displaystyle\sum_{\substack{j=1\\j\neq k}}^{K}
            p_j\,\left | \mathbf{v}_k^H \mathbf{\Pi}(\boldsymbol{\theta}_{\alpha})\,\mathbf{h}_j \right |^2
        + \sigma^2\,\mathbf{v}_k^H
            \mathbf{\Pi}(\boldsymbol{\theta}_{\alpha})\,
            \mathbf{\Pi}(\boldsymbol{\theta}_{\alpha})^H
            \mathbf{v}_k
    }.
\end{equation}$$ A key advantage of this parameterization is that the
Lorentzian constraint is satisfied by construction for any
$\boldsymbol{\theta}_{\alpha} \in \mathbb{R}^{ML}$, eliminating the need
for either a relaxation or a projection step.

##### Log-sum-exp smooth surrogate

The objective of this section is to develop a gradient-based
optimisation scheme that avoids the computational burden of the SDP
approach. The core difficulty is that $\min_k \mathrm{SINR}_{k,\alpha}$
is non-differentiable, which prevents direct gradient computation. It is
therefore replaced by the log-sum-exp (softmin) smooth
surrogate [@SmoothOfMaxMin] $$\begin{equation}
    f_{\alpha}(\rho,\boldsymbol{\theta}_{\alpha}) = -\frac{1}{\rho} \log \left( \sum_{k = 1}^K \exp \left( -\rho  \textrm{ SINR}_{k,\alpha}(\boldsymbol{\theta}_{\alpha})\right)\right)
\end{equation}$$ $\rho > 0$ is the inverse temperature parameter
controlling the sharpness of the approximation.

Let $m = \min_k\,\mathrm{SINR}_{k,\alpha}$. Since
$\mathrm{SINR}_{k,\alpha} \geq m$ for all $k$, the exponentials satisfy
$$\begin{equation}
    0 < \exp(-\rho\,\mathrm{SINR}_{k,\alpha}) \leq \exp(-\rho m), \quad \forall k.
\end{equation}$$ The sum over all $K$ users satisfies the two-sided
bound $$\begin{equation}
    \exp(-\rho m)
    \;\leq\; \sum_{k=1}^{K}\exp(-\rho\,\mathrm{SINR}_{k,\alpha})
    \;\leq\; K\exp(-\rho m).
\end{equation}$$ Since $-\frac{1}{\rho}\log(\cdot)$ is strictly
decreasing for $\rho > 0$, applying it to each side reverses the
inequalities: $$\begin{equation}
    -\frac{1}{\rho}\log\!\left(K e^{-\rho m}\right)
    \;\leq\; \frac{-1}{\rho}\log \left(\sum_{k = 1}^K \exp \left( -\rho  \textrm{ SINR}_{k,\alpha}\right)\right)
    \;\leq\; -\frac{1}{\rho}\log\!\left(e^{-\rho m}\right).
\end{equation}$$ Expanding both sides yields to $$\begin{equation}
    m - \frac{\log K}{\rho} \;\leq\; f_\alpha \;\leq\; m.
\end{equation}$$ The surrogate $f_\alpha$ satisfies, therefore, the
two-sided bound $$\begin{equation}
    \min_k\,\mathrm{SINR}_{k,\alpha} - \frac{\log K}{\rho}
    \;\leq\; f_{\alpha}(\rho, \boldsymbol{\theta}_{\alpha})
    \;\leq\; \min_k\,\mathrm{SINR}_{k,\alpha},
\end{equation}$$ and the approximation error
$|f_\alpha - m| \leq \log(K)/\rho$ vanishes as $\rho \to \infty$, which
establishes pointwise convergence.

Maximising $f_\alpha$ over $\boldsymbol{\theta}_\alpha$ therefore
maximises a differentiable surrogate whose gap to the true objective is
at most $\log(K)/\rho$ and can be made arbitrarily small by increasing
$\rho$.

##### Gradient computation

The surrogate $f_\alpha$ is maximised via gradient ascent. By the chain
rule, the gradient with respect to the $i$-th phase is
$$\begin{equation}
    \frac{\partial f_\alpha}{\partial \theta_i}
    = \sum_{k=1}^{K}
        \frac{\partial f_\alpha}{\partial \mathrm{SINR}_{k,\alpha}}\,
        \frac{\partial \mathrm{SINR}_{k,\alpha}}{\partial \theta_i}.
\end{equation}$$ The first factor is computed analytically.
Differentiating $f_\alpha$ with respect to $\mathrm{SINR}_{k,\alpha}$
gives the $k$-th softmin weight: $$\begin{align}
    w_k
    \triangleq \frac{\partial f_\alpha}{\partial \mathrm{SINR}_{k,\alpha}}
    &= \frac{\partial}{\partial \mathrm{SINR}_{k,\alpha}}
       \left[
           -\frac{1}{\rho}\log\!\left(\exp(-\rho\,\mathrm{SINR}_{k,\alpha}) +
               \sum_{\substack{j=1 \\ j \neq k}}^{K}\exp(-\rho\,\mathrm{SINR}_{j,\alpha})
           \right)
       \right] \notag \\
    &= -\frac{1}{\rho}\cdot
       \frac{-\rho\exp(-\rho\,\mathrm{SINR}_{k,\alpha})}
            {\sum_{j=1}^{K}\exp(-\rho\,\mathrm{SINR}_{j,\alpha})} \notag \\
    &= \frac{\exp(-\rho\,\mathrm{SINR}_{k,\alpha})}
            {\sum_{j=1}^{K}\exp(-\rho\,\mathrm{SINR}_{j,\alpha})}.
\end{align}$$ By construction, the weights $\{w_k\}$ are $w_k \geq 0$
for all $k$ and $\sum_{k=1}^{K} w_k = 1$. As $\rho$ increases,
$w_k \rightarrow 1$ for the weakest user and $w_k \rightarrow 0$ for all
the others. The gradient naturally targets the bottleneck user, giving
the gradient a natural max-min fairness interpretation. The overall
gradient then reads $$\begin{equation}
    \frac{\partial f_\alpha}{\partial \theta_i}
    = \sum_{k=1}^{K} w_k\,\frac{\partial \mathrm{SINR}_{k,\alpha}}{\partial \theta_i}.
\end{equation}$$

The second factor,
$\partial \mathrm{SINR}_{k,\alpha}/\partial \theta_i$, does not admit a
simple closed form due to the non-linear dependence of
$\mathrm{SINR}_{k,\alpha}$ on $\boldsymbol{\theta}_\alpha$ through the
DMA response. It is therefore approximated by a central finite
difference: $$\begin{equation}
    \frac{\partial \mathrm{SINR}_{k,\alpha}}{\partial \theta_i}
    \approx
    \frac{
        \mathrm{SINR}_{k,\alpha}(\boldsymbol{\theta}_\alpha + \epsilon\,\mathbf{e}_i)
        - \mathrm{SINR}_{k,\alpha}(\boldsymbol{\theta}_\alpha - \epsilon\,\mathbf{e}_i)
    }{2\epsilon},
\end{equation}$$ where $\mathbf{e}_i \in \mathbb{R}^{ML}$ is the $i$-th
basis vector and $\epsilon > 0$ is the finite-difference step size. The
central scheme is preferred over a forward difference as it achieves
second-order accuracy, i.e. an approximation error of
$\mathcal{O}(\epsilon^2)$ rather than $\mathcal{O}(\epsilon)$.

##### Update rule

The landscape of $f_\alpha$ with respect to $\boldsymbol{\theta}_\alpha$
is non-convex, making plain gradient ascent prone to slow convergence in
flat regions and oscillations in narrow valleys. To mitigate these
issues, a normalized gradient ascent with momentum is
adopted [@Momentum]. The search direction at iteration $t$ is computed
as $$\begin{equation}
    \mathbf{d}^{(t)} = \mu\,\mathbf{d}^{(t-1)}
    + \frac{\nabla_{\boldsymbol{\theta}_\alpha} f_\alpha(\boldsymbol{\theta}_\alpha^{(t)})}
           {\|\nabla_{\boldsymbol{\theta}_\alpha} f_\alpha(\boldsymbol{\theta}_\alpha^{(t)})\|},
\end{equation}$$ where $\mu \in [0,1)$ is the momentum coefficient.
Gradient normalization ensures that the magnitude of the search
direction is controlled independently of the gradient norm, preventing
large gradient steps from destabilizing the iterates. The phases are
then updated along $\mathbf{d}^{(t)}$: $$\begin{equation}
    \boldsymbol{\theta}_\alpha^{(t+1)}
    = \boldsymbol{\theta}_\alpha^{(t)} + \eta_t\,\mathbf{d}^{(t)}, \label{Eq:grad_theta}
\end{equation}$$ where $\eta_t > 0$ is the step size at iteration $t$,
selected by a backtracking line search [@optiBook]. Starting from an
initial step length $\eta_0$, the step size is halved until a sufficient
increase in $f_\alpha$ is achieved: $$\begin{equation}
    \eta_t = \max\!\left\{
        2^{-i}\eta_0 \;:\;
        f_\alpha\!\left(
            \boldsymbol{\theta}_\alpha^{(t)} + 2^{-i}\eta_0\,\mathbf{d}^{(t)}
        \right) > f_\alpha\!\left(\boldsymbol{\theta}_\alpha^{(t)}\right),
        \quad i = 0, 1, \ldots
    \right\}. \label{eq:eta_n}
\end{equation}$$ This strategy selects the largest power-of-two fraction
of $\eta_0$ that guarantees a strict increase of the surrogate, at the
cost of a few additional function evaluations per iteration.

Since $f_\alpha$ is only a smooth surrogate of the true objective, the
best iterate is tracked with respect to the original max-min criterion
throughout optimization: $$\begin{equation}
    \boldsymbol{\theta}_\alpha^\star
    = \operatorname*{arg\,max}_{t}\;\min_k\;
      \mathrm{SINR}_{k,\alpha}\!\left(\boldsymbol{\theta}_\alpha^{(t)}\right). \label{Eq:Update_theta}
\end{equation}$$ This ensures that the returned solution is optimal in
terms of the true worst-user SINR, regardless of any approximation error
introduced by the surrogate.

### Channel Modeling

This section describes the propagation channel model used to relate the
transmitted signals to the received signals at each access point (AP).
The performance of cell-free MIMO systems is highly affected by fading
phenomena.

#### Small-Scale Fading: Saleh-Valenzuela Cluster Model

##### Model Structure

The small-scale channel between UE $k$ and AP $a$ is characterized using
the [SV]{acronym-label="SV" acronym-form="singular+full"} framework
[@SV]. As a narrowband clustered model, the SV framework is particularly
effective for simulating mmWave propagation, where high free-space path
loss results in limited spatial selectivity [@channelSV]. In this model,
multipath components are organized into $N_{cl}$ clusters, each
containing $r = \lfloor{N_{ray}/N_{cl}}\rfloor$ rays. This structure
reflects the physical reality that reflections originating from the same
large scatterer (such as building facade) arrive at the receiver with
similar angles of arrival and are thus grouped into a cluster.

The channel vector from UE $k$ to AP $a$ is $$\begin{equation}
    \mathbf{h}_{a,k} = \frac{\sqrt{\beta_{a,k}}}{\sqrt{N_{\mathrm{cl}} \cdot r}}
    \sum_{c=1}^{N_{\mathrm{cl}}} \sum_{r'=1}^{r}
    \alpha_{r',c}\,\mathbf{a}(\phi_{r',c},\vartheta_{r',c}),
    \label{eq:channel}
\end{equation}$$ where $\alpha_{r',c} \in \mathbb{C}$ represents the
complex path gain of the $r'$-th ray in cluster $c$, The term
$\mathbf{a}(\phi, \vartheta)$ denotes the [UPA]{acronym-label="UPA"
acronym-form="singular+full"} steering vector at azimuth $\phi$ and
elevation $\vartheta$. Finally, the normalization factor
$1/\sqrt{N_{\mathrm{cl}} \cdot r}$ is applied to ensure unit expected
power per antenna element.

### Algorithms

This section presents the algorithm implementation of the optimization
problems that were presented in section
[3](#sec:OPT){reference-type="ref" reference="sec:OPT"}. The proposed
algorithms solve the Max--Min fairness for DMA Cell-Free mMIMO via SDR
or ascent-gradient based scheme. This section presents both algorithms
and provide a comparison of the two approaches.

#### Initialization {#sec:init}

Both algorithms share the same initialization procedure. The DMA phase
vectors $\{\boldsymbol{\theta}_a^{(0)}\}$ are drawn uniformly at random
from $[0, 2\pi)^{ML}$, from which the weight matrices
$\{\mathbf{Q}_a^{(0)}\}$ are obtained via the Lorentzian mapping
([\[Eq:Lor_Constr\]](#Eq:Lor_Constr){reference-type="ref"
reference="Eq:Lor_Constr"}). The transmit powers are initialized at
their maximum values, $p_k^{(0)} = P_{k,\max}$ for all $k$. The
composite response matrix $\boldsymbol{\Pi}^{(0)}$ and the MMSE receive
filters $\{\mathbf{v}_k^{(0)}\}$ are then computed, and the initial
worst-user SINR $t^{(0)} = \min_k \mathrm{SINR}_k^{(0)}$ is recorded.

#### SDR-Based - Algorithm

:::: algorithm
::: algorithmic
Channels $\{\mathbf{h}_k\}_{k=1}^K$, system parameters
$A, K, M, L, \sigma^2$, power budgets $\{P_{k,\max}\}_{k=1}^K$

**Initialize** $\{\boldsymbol{\theta}_a^{(0)}\}$,
$\{\mathbf{Q}_a^{(0)}\}$, $\{p_k^{(0)}\}$, $\boldsymbol{\Pi}^{(0)}$,
$\{\mathbf{v}_k^{(0)}\}$, $t^{(0)} = \min_k \mathrm{SINR}_k^{(0)}$ (see
Section [5.1](#sec:init){reference-type="ref" reference="sec:init"})

Compute reduced matrices $\{\mathbf{C}_{k,\alpha,j}^r\}$
([\[Eq:Ckaj\]](#Eq:Ckaj){reference-type="ref" reference="Eq:Ckaj"}) and
$\{\mathbf{D}_{k,\alpha}^r\}$
([\[Eq:Dka\]](#Eq:Dka){reference-type="ref" reference="Eq:Dka"})

Solve the SDR feasibility problem
([\[Eq:SDP_it\]](#Eq:SDP_it){reference-type="ref"
reference="Eq:SDP_it"}) via bisection on $t$ to obtain
$\tilde{\mathbf{Q}}_\alpha^{r,\star}$

**Rank-one recovery:** Extract $\bar{\mathbf{q}}_\alpha^{r,(i)}$ via
rank-one decomposition
([\[Eq:recoverrank1\]](#Eq:recoverrank1){reference-type="ref"
reference="Eq:recoverrank1"}) Extract $\bar{\mathbf{q}}_\alpha^{r,(i)}$
via Gaussian randomization
([\[Eq:Gaussian\]](#Eq:Gaussian){reference-type="ref"
reference="Eq:Gaussian"})

Evaluate $t^{(i)} = \min_k \mathrm{SINR}_k$ using
$\bar{\mathbf{q}}_\alpha^{r,(i)}$

$\bar{\mathbf{q}}_\alpha^{r,\star}
                   \leftarrow \bar{\mathbf{q}}_\alpha^{r,(i)}$,
$t^\star \leftarrow t^{(i)}$ Recover $\mathbf{Q}_\alpha^\star$ via
([\[Eq:RecoverQ\]](#Eq:RecoverQ){reference-type="ref"
reference="Eq:RecoverQ"}) Update $\boldsymbol{\Pi}$: replace block
$\alpha$ with $\mathbf{Q}_\alpha^\star \mathbf{G}_\alpha$ Update
$\{\mathbf{v}_k\}$ via MMSE
([\[Eq:MMSE\]](#Eq:MMSE){reference-type="ref" reference="Eq:MMSE"})

**Power optimization:** build $\mathbf{Z},
           \boldsymbol{\eta}$
([\[Eq:Z_eta\]](#Eq:Z_eta){reference-type="ref" reference="Eq:Z_eta"});
solve for $\mathbf{p}^\star$ by bisection and LP
([\[OP:2-2\]](#OP:2-2){reference-type="ref" reference="OP:2-2"})

Update $t^\star \leftarrow \min_k \mathrm{SINR}_k(\mathbf{p}^\star)$

Optimized weights $\{\mathbf{Q}_a^\star\}$, receiver
$\{\mathbf{v}_k^\star\}$, transmit powers $\{p_k^\star\}$, worst-UE SINR
$t^\star$
:::
::::

At each inner iteration, the update of $\mathbf{Q}_\alpha$ for a fixed
AP $\alpha$ requires solving the non-convex problem
$\mathcal{P}(2\text{-}3\alpha^{\mathrm{lifted}})$
([\[Opt:lifted\]](#Opt:lifted){reference-type="ref"
reference="Opt:lifted"}), which is made tractable via
[SDR]{acronym-label="SDR" acronym-form="singular+full"}. The SDR drops
the rank-one constraint on $\tilde{\mathbf{Q}}_\alpha^r$, yielding a
convex [SDP]{acronym-label="SDP" acronym-form="singular+full"} that is
solved to global optimality using the CVX, a package for specifying and
solving convex programs [@cvx],[@gb08].

A critical design choice of
Algorithm [\[alg:ao_sdp\]](#alg:ao_sdp){reference-type="ref"
reference="alg:ao_sdp"} is that a candidate solution
$\bar{\mathbf{q}}_\alpha^{r,(i)}$ is accepted *only if it strictly
improves the current worst-user SINR* $t^\star$. This conservative
acceptance rule is necessary because the SDR is a relaxation: the SDP
may be feasible for a given threshold $t$ even though no rank-one
solution achieving that threshold exists. Rank-one recovery introduces
an additional approximation error, so the recovered candidate is not
guaranteed to improve the objective. Conditioning the update on an
observed improvement of $t^\star$ ensures that the sequence
$\{t^{\star,(n)}\}$ is monotonically non-decreasing across outer
iterations. It provides a practical convergence guarantee since the
worst-case per-user SINR bounded above by the [FD]{acronym-label="FD"
acronym-form="singular+full"} beamforming solution.

#### Gradient-Ascent-Based Algorithm

:::: algorithm
::: algorithmic
Channels $\{\mathbf{h}_k\}_{k=1}^K$, system parameters
$A, K, M, L, \sigma^2$, power budgets $\{P_{k,\max}\}_{k=1}^K$, inverse
temperature schedule $\{\rho^{(n)}\}$, momentum coefficient $\mu$,
initial step size $\eta_0$

**Initialize** $\{\boldsymbol{\theta}_a^{(0)}\}$,
$\{\mathbf{Q}_a^{(0)}\}$, $\{p_k^{(0)}\}$, $\boldsymbol{\Pi}^{(0)}$,
$\{\mathbf{v}_k^{(0)}\}$, $t^{(0)} = \min_k \mathrm{SINR}_k^{(0)}$ (see
Section [5.1](#sec:init){reference-type="ref" reference="sec:init"})

Compute gradient $\nabla_{\boldsymbol{\theta}_\alpha} f_\alpha$ via
finite differences
([\[Eq:grad_theta\]](#Eq:grad_theta){reference-type="ref"
reference="Eq:grad_theta"})

Update search direction with momentum:
$\mathbf{d}^{(t)} = \mu\,\mathbf{d}^{(t-1)}
               + \nabla_{\boldsymbol{\theta}_\alpha} f_\alpha
               \,/\,\|\nabla_{\boldsymbol{\theta}_\alpha} f_\alpha\|$

Select step size $\eta_t$ by backtracking line search
([\[eq:eta_n\]](#eq:eta_n){reference-type="ref" reference="eq:eta_n"})

Update phases: $\boldsymbol{\theta}_\alpha^{(t+1)}
               \leftarrow \boldsymbol{\theta}_\alpha^{(t)}
               + \eta_t\,\mathbf{d}^{(t)}$

Track best iterate: $\boldsymbol{\theta}_\alpha^\star
               \leftarrow \arg\max_{t}\,\min_k\,
               \mathrm{SINR}_k(\boldsymbol{\theta}_\alpha^{(t)})$

Recover $\mathbf{Q}_\alpha^\star$ via Lorentzian mapping
([\[Eq:Lor_Constr\]](#Eq:Lor_Constr){reference-type="ref"
reference="Eq:Lor_Constr"})

Update $\boldsymbol{\Pi}$: replace block $\alpha$ with
$\mathbf{Q}_\alpha^\star \mathbf{G}_\alpha$

Update $\{\mathbf{v}_k\}$ via MMSE
([\[Eq:MMSE\]](#Eq:MMSE){reference-type="ref" reference="Eq:MMSE"})

**Power optimization:** build $\mathbf{Z},
           \boldsymbol{\eta}$
([\[Eq:Z_eta\]](#Eq:Z_eta){reference-type="ref" reference="Eq:Z_eta"});
solve for $\mathbf{p}^\star$ by bisection and LP
([\[OP:2-2\]](#OP:2-2){reference-type="ref" reference="OP:2-2"})

Update $t^\star \leftarrow \min_k \mathrm{SINR}_k(\mathbf{p}^\star)$

Optimized weights $\{\mathbf{Q}_a^\star\}$, receiver
$\{\mathbf{v}_k^\star\}$, transmit powers $\{p_k^\star\}$, worst-user
SINR $t^\star$
:::
::::

### Conclusion
