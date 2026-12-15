<html>
<body>
<!--StartFragment--><h1><span>Methodological Guide to the 1D Stratified Thermal Storage Tank Models</span></h1><h2><span>1. Purpose and methodological scope</span></h2><p><span>The </span><code><span>dh-stratified-tank</span></code><span> repository contains four reduced-order numerical representations of a vertical sensible hot-water storage tank:</span></p><ol start="1"><li><p><strong><span>Plug flow</span></strong></p></li><li><p><strong><span>Multi-node</span></strong></p></li><li><p><strong><span>Finite difference</span></strong></p></li><li><p><strong><span>Finite volume</span></strong></p></li></ol><p><span>Although all four methods use the same general tank geometry, operating convention, and input/output structure, they should not be interpreted as four numerical implementations of exactly the same mathematical model.</span></p><p><span>Their methodological foundations differ.</span></p>
Method | Fundamental representation | Axial transport | Explicit axial diffusion | Main methodological role
-- | -- | -- | -- | --
Plug flow | Piston transport on a fixed 1D grid | Semi-Lagrangian advection | No | Idealized stratification reference
Multi-node | Well-mixed vertical layers | Discrete directional layer exchange | No | Lightweight system-level storage model
Finite difference | Differential form of 1D advection-diffusion-loss PDE | First-order upwind | Yes | PDE-oriented numerical model
Finite volume | Integral conservation form of the same PDE | Upwind face fluxes | Yes | Control-volume and conservation-oriented model

<div><hr></div><h1><span>32. How to use the repository</span></h1><h2><span>32.1 Clone the repository</span></h2><pre><code><span>git clone https://github.com/DrTol/dh-stratified-tank.git
cd dh-stratified-tank</span></code></pre><p><span>Install the required packages:</span></p><pre><code><span>python -m pip install numpy matplotlib</span></code></pre><p><span>NumPy is required by the solvers.</span></p><p><span>Matplotlib is only required for plotting.</span></p><div><hr></div><h1><span>33. Recommended import structure</span></h1><p><span>Each solver module defines a class named </span><code><span>TankParams</span></code><span>.</span></p><p><span>To avoid namespace confusion when comparing multiple solvers, import the modules rather than repeatedly importing </span><code><span>TankParams</span></code><span> into the same namespace:</span></p><pre><code><span>import numpy as np

import plugflow as pf
import multinode as mn
import fd_cn as fd
import fv_cn as fv</span></code></pre><p><span>This is clearer than:</span></p><pre><code><span>from plugflow import TankParams
from multinode import TankParams
from fd_cn import TankParams
from fv_cn import TankParams</span></code></pre><p><span>because the latter repeatedly replaces the same Python name.</span></p><div><hr></div><h1><span>34. Define the tank</span></h1><p><span>Example:</span></p><pre><code><span>H = 6.0
D = 2.0
A = 0.25 * np.pi * D**2
Nz = 40

rho = 985.0
cp = 4180.0

UA_side_per_m = 3.0
UA_top = 4.0
UA_bot = 6.0</span></code></pre><p><span>For one solver:</span></p><pre><code><span>params = fv.TankParams(
    H=H,
    A=A,
    Nz=Nz,
    rho=rho,
    cp=cp,
    UA_side_per_m=UA_side_per_m,
    UA_top=UA_top,
    UA_bot=UA_bot,
)</span></code></pre><p><span>The four </span><code><span>TankParams</span></code><span> classes currently use the same fields.</span></p><div><hr></div><h1><span>35. Define the reporting time grid</span></h1><p><code><span>time_s</span></code><span> contains </span><strong><span>time boundaries</span></strong><span>.</span></p><p><span>Therefore, if N</span><span>&lt;sub&gt;</span><span>t</span><span>&lt;/sub&gt;</span><span> operating intervals are required:</span></p><ul><li><p><code><span>time_s</span></code><span> has length N</span><span>&lt;sub&gt;</span><span>t</span><span>&lt;/sub&gt;</span><span> + 1;</span></p></li><li><p><code><span>m_dot</span></code><span> has length N</span><span>&lt;sub&gt;</span><span>t</span><span>&lt;/sub&gt;</span><span>;</span></p></li><li><p><code><span>T_in</span></code><span> has length N</span><span>&lt;sub&gt;</span><span>t</span><span>&lt;/sub&gt;</span><span>.</span></p></li></ul><p><span>Example:</span></p><pre><code><span>dt = 60.0
time_s = np.arange(0.0, 3600.0 + dt, dt)

Nt = len(time_s) - 1</span></code></pre><div><hr></div><h1><span>36. Define the operating schedule</span></h1><h2><span>Charging</span></h2><p><span>Positive mass flow means charging from top to bottom:</span></p><pre><code><span>m_dot = np.full(Nt, 4.0)
T_in = np.full(Nt, 80.0)</span></code></pre><div><hr></div><h2><span>Discharging</span></h2><p><span>Negative mass flow means bottom-to-top flow:</span></p><pre><code><span>m_dot = np.full(Nt, -4.0)
T_in = np.full(Nt, 40.0)</span></code></pre><p><span>During discharging, </span><code><span>T_in</span></code><span> should represent the actual temperature of the fluid entering the </span><strong><span>bottom</span></strong><span> of the tank.</span></p><p><span>This is particularly important when building a district-heating charging/discharging cycle.</span></p><div><hr></div><h1><span>37. Important note on </span><code><span>examplescript.py</span></code></h1><p><span>The current example helper uses one constant </span><code><span>T_in</span></code><span> value in its demonstration schedule.</span></p><p><span>If the </span><code><span>demo</span></code><span> schedule is changed from charging to discharging while </span><code><span>T_in</span></code><span> remains 80 °C, the model will interpret this literally as </span><strong><span>80 °C water entering the bottom during discharge</span></strong><span>.</span></p><p><span>That may be useful for numerical testing, but it is not representative of a conventional DH discharge cycle.</span></p><p><span>For a physically meaningful charge-idle-discharge schedule, define </span><code><span>T_in</span></code><span> separately for each operating period.</span></p><p><span>For example:</span></p><pre><code><span>m_dot = np.zeros(Nt)
T_in = np.zeros(Nt)

n_charge = 40
n_idle = 20

m_dot[:n_charge] = 4.0
T_in[:n_charge] = 80.0

m_dot[n_charge:n_charge+n_idle] = 0.0
T_in[n_charge:n_charge+n_idle] = 40.0

m_dot[n_charge+n_idle:] = -4.0
T_in[n_charge+n_idle:] = 40.0</span></code></pre><p><span>Adjust indices to the actual time-step duration.</span></p><div><hr></div><h1><span>38. Ambient temperature</span></h1><p><code><span>T_amb</span></code><span> can be a scalar:</span></p><pre><code><span>T_amb = 20.0</span></code></pre><p><span>or a time series:</span></p><pre><code><span>T_amb = np.full(Nt, 20.0)</span></code></pre><p><span>The time-series form must have length N</span><span>&lt;sub&gt;</span><span>t</span><span>&lt;/sub&gt;</span><span>.</span></p><div><hr></div><h1><span>39. Initial temperature profile</span></h1><p><span>The initial state must contain N</span><span>&lt;sub&gt;</span><span>z</span><span>&lt;/sub&gt;</span><span> temperatures ordered:</span></p><blockquote><p><span>bottom → top</span></p></blockquote><p><span>Uniform example:</span></p><pre><code><span>T_init = np.full(Nz, 40.0)</span></code></pre><p><span>Stratified example:</span></p><pre><code><span>T_init = np.linspace(40.0, 80.0, Nz)</span></code></pre><p><span>The second example represents:</span></p><ul><li><p><span>approximately 40 °C at the bottom;</span></p></li><li><p><span>approximately 80 °C at the top.</span></p></li></ul><div><hr></div><h1><span>40. Temperature units</span></h1><p><span>The models can use °C or K because the governing equations use temperature differences and constant thermophysical properties.</span></p><p><span>However:</span></p><blockquote><p><strong><span>All supplied temperatures must use the same temperature scale.</span></strong></p></blockquote><p><span>Do not mix Celsius and kelvin values within one simulation.</span></p><div><hr></div><h1><span>41. Run the plug-flow model</span></h1><pre><code><span>params_pf = pf.TankParams(
    H=H,
    A=A,
    Nz=Nz,
    rho=rho,
    cp=cp,
    UA_side_per_m=UA_side_per_m,
    UA_top=UA_top,
    UA_bot=UA_bot,
)

result_pf = pf.run_plug_flow(
    time_s=time_s,
    m_dot=m_dot,
    T_in=T_in,
    T_amb=T_amb,
    T_init=T_init,
    params=params_pf,
)</span></code></pre><div><hr></div><h1><span>42. Run the multi-node model</span></h1><pre><code><span>params_mn = mn.TankParams(
    H=H,
    A=A,
    Nz=Nz,
    rho=rho,
    cp=cp,
    UA_side_per_m=UA_side_per_m,
    UA_top=UA_top,
    UA_bot=UA_bot,
)

result_mn = mn.run_multi_node(
    time_s=time_s,
    m_dot=m_dot,
    T_in=T_in,
    T_amb=T_amb,
    T_init=T_init,
    params=params_mn,
)</span></code></pre><p><span>Before running long studies, calculate:</span></p><pre><code><span>dz = H / Nz
m_cell = rho * A * dz
Co_node = np.max(np.abs(m_dot)) * dt / m_cell

print(Co_node)</span></code></pre><p><span>For the current implementation, aim for:</span></p><pre><code><span>Co_node &lt;= 1</span></code></pre><p><span>and preferably lower when thermocline resolution matters.</span></p><div><hr></div><h1><span>43. Run the finite-difference model</span></h1><pre><code><span>params_fd = fd.TankParams(
    H=H,
    A=A,
    Nz=Nz,
    rho=rho,
    cp=cp,
    UA_side_per_m=UA_side_per_m,
    UA_top=UA_top,
    UA_bot=UA_bot,
)

result_fd = fd.run_fd_cn(
    time_s=time_s,
    m_dot=m_dot,
    T_in=T_in,
    T_amb=T_amb,
    T_init=T_init,
    params=params_fd,
    theta=0.55,
    D_ax=1e-4,
    safety=0.9,
    fo_cap=1.0,
)</span></code></pre><div><hr></div><h1><span>44. Run the finite-volume model</span></h1><pre><code><span>params_fv = fv.TankParams(
    H=H,
    A=A,
    Nz=Nz,
    rho=rho,
    cp=cp,
    UA_side_per_m=UA_side_per_m,
    UA_top=UA_top,
    UA_bot=UA_bot,
)

result_fv = fv.run_fv_cn(
    time_s=time_s,
    m_dot=m_dot,
    T_in=T_in,
    T_amb=T_amb,
    T_init=T_init,
    params=params_fv,
    theta=0.55,
    D_ax=1e-4,
    safety=0.9,
    fo_cap=1.0,
)</span></code></pre><div><hr></div><h1><span>45. Output structure</span></h1><p><span>Each solver returns the same principal output keys.</span></p><h2><code><span>T_hist</span></code></h2><pre><code><span>T_hist = result["T_hist"]</span></code></pre><p><span>Shape:</span></p><pre><code><span>(Nt + 1, Nz)</span></code></pre><p><span>Interpretation:</span></p><pre><code><span>T_hist[k, 0]</span></code></pre><p><span>is the bottom-cell temperature, while:</span></p><pre><code><span>T_hist[k, -1]</span></code></pre><p><span>is the top-cell temperature.</span></p><div><hr></div><h2><code><span>T_return</span></code></h2><pre><code><span>T_return = result["T_return"]</span></code></pre><p><span>This represents the outlet temperature seen by the external system.</span></p><p><span>During:</span></p><ul><li><p><span>charging: outlet is at the bottom;</span></p></li><li><p><span>discharging: outlet is at the top;</span></p></li><li><p><span>idle: no physical outlet exists.</span></p></li></ul><p><span>Therefore during idle:</span></p><pre><code><span>T_return = NaN</span></code></pre><div><hr></div><h2><code><span>Q_loss_W</span></code></h2><pre><code><span>Q_loss_W = result["Q_loss_W"]</span></code></pre><p><span>This is the average ambient heat-transfer rate over each reporting interval.</span></p><p><span>Positive value:</span></p><blockquote><p><span>net heat loss from tank to ambient.</span></p></blockquote><p><span>Negative value:</span></p><blockquote><p><span>net heat gain from ambient to tank.</span></p></blockquote><div><hr></div><h2><code><span>meta</span></code></h2><pre><code><span>meta = result["meta"]</span></code></pre><p><span>This includes:</span></p><ul><li><p><span>cell height </span><code><span>dz</span></code><span>;</span></p></li><li><p><span>inlet/outlet port identification for every interval.</span></p></li></ul><div><hr></div><h1><span>46. Comparing all four methods</span></h1><p><span>For a scientifically meaningful comparison, use identical:</span></p><ul><li><p><span>tank geometry;</span></p></li><li><p><span>N</span><span>&lt;sub&gt;</span><span>z</span><span>&lt;/sub&gt;</span><span>;</span></p></li><li><p><span>fluid properties;</span></p></li><li><p><span>initial temperature field;</span></p></li><li><p><span>mass-flow schedule;</span></p></li><li><p><span>inlet-temperature schedule;</span></p></li><li><p><span>ambient temperature;</span></p></li><li><p><span>tank heat-loss parameters.</span></p></li></ul><p><span>For the PDE methods, additionally document:</span></p><ul><li><p><span>Dₐₓ;</span></p></li><li><p><span>θ;</span></p></li><li><p><span>safety;</span></p></li><li><p><code><span>fo_cap</span></code><span>.</span></p></li></ul><div><hr></div><h1><span>47. Important comparison caution: Dₐₓ = 0</span></h1><p><span>When comparing the PDE solvers against plug flow or multi-node, one might set:</span></p><pre><code><span>D_ax = 0.0</span></code></pre><p><span>However:</span></p><blockquote><p><span>Dₐₓ = 0 removes the explicit physical/effective diffusion term but does not remove numerical diffusion from first-order upwind advection.</span></p></blockquote><p><span>Therefore, the FD/FV solution can still show a broader thermocline than the plug-flow solution.</span></p><div><hr></div><h1><span>48. Grid-convergence study</span></h1><p><span>For publication-quality work, repeat the simulation using several values of N</span><span>&lt;sub&gt;</span><span>z</span><span>&lt;/sub&gt;</span><span>.</span></p><p><span>For example:</span></p><pre><code><span>Nz = 10
Nz = 20
Nz = 40
Nz = 80
Nz = 160</span></code></pre><p><span>Monitor quantities such as:</span></p><ul><li><p><span>outlet temperature;</span></p></li><li><p><span>thermocline position;</span></p></li><li><p><span>thermocline thickness;</span></p></li><li><p><span>stored energy;</span></p></li><li><p><span>heat loss.</span></p></li></ul><p><span>A result should not be treated as numerically converged merely because the solver remains stable.</span></p><div><hr></div><h1><span>49. Time-resolution study</span></h1><p><span>Likewise compare several reporting intervals.</span></p><p><span>For example:</span></p><pre><code><span>Δt = 300 s
Δt = 120 s
Δt = 60 s
Δt = 30 s
Δt = 10 s</span></code></pre><p><span>This is especially important for:</span></p><ul><li><p><span>multi-node modelling;</span></p></li><li><p><span>plug-flow interpolation;</span></p></li><li><p><span>rapidly changing mass flows;</span></p></li><li><p><span>short charge/discharge cycles.</span></p></li></ul><p><span>The FD and FV models internally sub-step when necessary, but the external input schedule is still treated as constant over each reporting interval.</span></p><div><hr></div><h1><span>50. Energy-balance diagnostic</span></h1><p><span>The total sensible energy relative to an arbitrary temperature reference is proportional to:</span></p><p><span>$$E_{tank}=C_{cell}\sum_iT_i$$</span></p><p><span>For one reporting interval, an approximate open-system energy balance is:</span></p><p><span>$$\Delta E_{tank}\approx|\dot{m}|c_p\left(T_{in}-T_{out}\right)\Delta t-E_{loss}$$</span></p><p><span>A useful numerical residual is therefore:</span></p><p><span>$$R_E=\Delta E_{tank}-|\dot{m}|c_p\left(T_{in}-T_{out}\right)\Delta t+E_{loss}$$</span></p><p><span>For a perfectly conservative discrete treatment:</span></p><p><span>$$R_E\rightarrow0$$</span></p><p><span>For idle conditions:</span></p><p><span>$$\Delta E_{tank}+E_{loss}=0$$</span></p><p><span>The repository regression tests explicitly verify this idle-storage balance for the FD and FV solvers.</span></p><div><hr></div><h1><span>51. Existing regression tests</span></h1><p><span>Run:</span></p><pre><code><span>python -m unittest discover -v</span></code></pre><p><span>The current tests verify important discrete properties of the FD and FV implementations, including:</span></p><ul><li><p><span>constant temperature preservation in an insulated idle tank;</span></p></li><li><p><span>energy conservation during insulated axial diffusion;</span></p></li><li><p><span>reduction of temperature nonuniformity under diffusion;</span></p></li><li><p><span>heat-loss ledger consistency;</span></p></li><li><p><span>multiple θ values;</span></p></li><li><p><span>N</span><span>&lt;sub&gt;</span><span>z</span><span>&lt;/sub&gt;</span><span> = 1 handling;</span></p></li><li><p><span>internal sub-stepping.</span></p></li></ul><p><span>These tests verify numerical properties.</span></p><p><span>They do </span><strong><span>not</span></strong><span> constitute experimental validation of real storage-tank behaviour.</span></p><div><hr></div><h1><span>52. Outlet-temperature timing when comparing methods</span></h1><p><span>There is a small implementation detail worth knowing when performing very strict method-to-method comparisons.</span></p><p><span>In the current plug-flow and multi-node solvers, </span><code><span>T_return</span></code><span> is sampled after the first half heat-loss step and before bulk transport.</span></p><p><span>In the FD and FV solvers, </span><code><span>T_return</span></code><span> is sampled from the state at the beginning of the reporting interval before the θ integration is performed.</span></p><p><span>For ordinary system-level time steps this difference may be small.</span></p><p><span>For rigorous solver benchmarking, however, it is preferable to define a common post-processing convention for outlet temperature directly from </span><code><span>T_hist</span></code><span>.</span></p><div><hr></div><h1><span>53. Choosing the appropriate method</span></h1><h2><span>Use plug flow when:</span></h2><ul><li><p><span>idealized stratification is of interest;</span></p></li><li><p><span>computational speed is important;</span></p></li><li><p><span>a sharp-thermocline reference is needed;</span></p></li><li><p><span>the result will be used as a comparison bound.</span></p></li></ul><h2><span>Use multi-node when:</span></h2><ul><li><p><span>storage is one component of a larger energy-system simulation;</span></p></li><li><p><span>simplicity is more important than PDE-level detail;</span></p></li><li><p><span>the time step can be selected so Co</span><span>&lt;sub&gt;</span><span>node</span><span>&lt;/sub&gt;</span><span> remains acceptable;</span></p></li><li><p><span>no explicit axial diffusivity model is required.</span></p></li></ul><h2><span>Use finite difference when:</span></h2><ul><li><p><span>the governing PDE is central to the study;</span></p></li><li><p><span>sensitivity to Dₐₓ is important;</span></p></li><li><p><span>numerical discretisation is being investigated;</span></p></li><li><p><span>θ-method behaviour is of interest.</span></p></li></ul><h2><span>Use finite volume when:</span></h2><ul><li><p><span>conservation and flux interpretation are important;</span></p></li><li><p><span>future extension toward more complex spatial models is expected;</span></p></li><li><p><span>a control-volume formulation is preferred;</span></p></li><li><p><span>inlet and outlet fluxes need a transparent physical interpretation.</span></p></li></ul><div><hr></div><h1><span>54. Methodological hierarchy</span></h1><p><span>The four models can be interpreted as progressively different representations of stratification rather than simply increasing levels of accuracy.</span></p><p><span>A useful hierarchy is:</span></p><pre><code><span>Idealized piston transport
        ↓
     Plug flow

Discrete mixed layers
        ↓
    Multi-node

Differential PDE representation
        ↓
 Finite difference

Control-volume PDE representation
        ↓
  Finite volume</span></code></pre><p><span>No method is universally superior.</span></p><p><span>Accuracy depends on:</span></p><ul><li><p><span>physical tank behaviour;</span></p></li><li><p><span>inlet design;</span></p></li><li><p><span>operating regime;</span></p></li><li><p><span>calibration;</span></p></li><li><p><span>grid size;</span></p></li><li><p><span>time step;</span></p></li><li><p><span>heat-loss assumptions;</span></p></li><li><p><span>Dₐₓ;</span></p></li><li><p><span>intended output quantity.</span></p></li></ul><div><hr></div><h1><span>55. Physical phenomena outside the present model family</span></h1><p><span>All four methods are one-dimensional reduced-order models.</span></p><p><span>They do not resolve directly:</span></p><ul><li><p><span>radial temperature gradients;</span></p></li><li><p><span>inlet jets;</span></p></li><li><p><span>diffuser hydrodynamics;</span></p></li><li><p><span>buoyancy plumes;</span></p></li><li><p><span>recirculation cells;</span></p></li><li><p><span>turbulence structure;</span></p></li><li><p><span>wall thermal inertia;</span></p></li><li><p><span>internal heat exchangers;</span></p></li><li><p><span>immersed coils;</span></p></li><li><p><span>temperature-dependent material properties;</span></p></li><li><p><span>multidimensional natural convection.</span></p></li></ul><p><span>If these effects govern system performance, the model should be:</span></p><ul><li><p><span>extended;</span></p></li><li><p><span>calibrated;</span></p></li><li><p><span>validated experimentally;</span></p></li><li><p><span>or replaced by an appropriate higher-fidelity approach.</span></p></li></ul><div><hr></div><h1><span>56. Reporting recommendations for scientific work</span></h1><p><span>When using this repository in a paper, report at minimum:</span></p><h3><span>Physical parameters</span></h3><ul><li><p><span>H;</span></p></li><li><p><span>A or tank diameter;</span></p></li><li><p><span>ρ;</span></p></li><li><p><span>cₚ;</span></p></li><li><p><span>UA′</span><span>&lt;sub&gt;</span><span>side</span><span>&lt;/sub&gt;</span><span>;</span></p></li><li><p><span>UA</span><span>&lt;sub&gt;</span><span>top</span><span>&lt;/sub&gt;</span><span>;</span></p></li><li><p><span>UA</span><span>&lt;sub&gt;</span><span>bot</span><span>&lt;/sub&gt;</span><span>.</span></p></li></ul><h3><span>Numerical parameters</span></h3><ul><li><p><span>selected method;</span></p></li><li><p><span>N</span><span>&lt;sub&gt;</span><span>z</span><span>&lt;/sub&gt;</span><span>;</span></p></li><li><p><span>external reporting interval;</span></p></li><li><p><span>θ for FD/FV;</span></p></li><li><p><span>Dₐₓ for FD/FV;</span></p></li><li><p><code><span>fo_cap</span></code><span>;</span></p></li><li><p><code><span>safety</span></code><span>.</span></p></li></ul><h3><span>Operating conditions</span></h3><ul><li><p><span>initial temperature profile;</span></p></li><li><p><span>inlet temperature;</span></p></li><li><p><span>mass-flow schedule;</span></p></li><li><p><span>ambient temperature;</span></p></li><li><p><span>charging/discharging convention.</span></p></li></ul><h3><span>Verification</span></h3><ul><li><p><span>grid sensitivity;</span></p></li><li><p><span>time-step sensitivity;</span></p></li><li><p><span>energy-balance check;</span></p></li><li><p><span>calibration or validation source where available.</span></p></li></ul><div><hr></div><h1><span>57. Recommended interpretation of the four-model comparison</span></h1><p><span>Using several models is scientifically useful because disagreement between them contains information.</span></p><p><span>For example:</span></p><ul><li><p><span>plug flow produces a sharp front;</span></p></li><li><p><span>multi-node spreading reflects layer mixing and discretisation;</span></p></li><li><p><span>FD/FV spreading reflects upwind numerical diffusion plus Dₐₓ;</span></p></li><li><p><span>increasing Dₐₓ represents stronger assumed physical/effective dispersion.</span></p></li></ul><p><span>Therefore, rather than asking:</span></p><blockquote><p><span>Which solver is correct?</span></p></blockquote><p><span>a more useful research question is often:</span></p><blockquote><p><span>Which physical and numerical assumptions are responsible for the difference between the solvers, and which assumption set is supported by measurements for the tank being studied?</span></p></blockquote><p><span>That distinction is central to using reduced-order storage models responsibly.</span></p><div><hr></div><h1><span>58. References</span></h1><h2><span>Plug-flow and multi-node foundations</span></h2><p><strong><span>[1] Kleinbach, E. M. (1990).</span></strong><span> </span><em><span>Performance Study of One-Dimensional Models for Stratified Thermal Storage Tank.</span></em><span> M.S. Thesis, University of Wisconsin-Madison, Solar Energy Laboratory.</span></p><p><strong><span>[2] Kleinbach, E. M., Beckman, W. A., &amp; Klein, S. A. (1993).</span></strong><span> Performance study of one-dimensional models for stratified thermal storage tanks. </span><em><span>Solar Energy, 50</span></em><span>(2), 155-166.</span><br><span>DOI: </span><code><span>10.1016/0038-092X(93)90087-5</span></code></p><p><span>This paper is particularly relevant to the distinction between classical </span><strong><span>multi-node</span></strong><span> and </span><strong><span>plug-flow</span></strong><span> tank models.</span></p><p><strong><span>[3] Yoo, H., &amp; Pak, E.-T. (1993).</span></strong><span> Theoretical model of the charging process for stratified thermal storage tanks. </span><em><span>Solar Energy, 51</span></em><span>(6), 513-519.</span><br><span>DOI: </span><code><span>10.1016/0038-092X(93)90136-C</span></code></p><p><span>This work provides useful theoretical context for idealized piston-flow stratification and Péclet-number effects.</span></p><div><hr></div><h2><span>Multi-node modelling</span></h2><p><strong><span>[4] Cadau, N., De Lorenzi, A., Gambarotta, A., Morini, M., &amp; Rossi, M. (2019).</span></strong><span> Development and Analysis of a Multi-Node Dynamic Model for the Simulation of Stratified Thermal Energy Storage. </span><em><span>Energies, 12</span></em><span>(22), 4275.</span><br><span>DOI: </span><code><span>10.3390/en12224275</span></code></p><p><span>This paper provides a modern physics-based multi-node formulation and discusses node discretisation and dynamic system integration.</span></p><p><strong><span>[5] Saloux, E., &amp; Candanedo, J. A. (2019).</span></strong><span> Modelling stratified thermal energy storage tanks using an advanced flowrate distribution of the received flow. </span><em><span>Applied Energy, 241</span></em><span>, 34-45.</span><br><span>DOI: </span><code><span>10.1016/j.apenergy.2019.02.075</span></code></p><p><span>This work is particularly relevant to node number, time-step effects, inlet-flow distribution, calibration, and district-heating-scale storage.</span></p><div><hr></div><h2><span>Finite-difference stratified-tank modelling</span></h2><p><strong><span>[6] Oppel, F. J., Ghajar, A. J., &amp; Moretti, P. M. (1986).</span></strong><span> Computer simulation of stratified heat storage. </span><em><span>Applied Energy, 23</span></em><span>(3), 205-224.</span><br><span>DOI: </span><code><span>10.1016/0306-2619(86)90055-3</span></code></p><p><span>This is an early one-dimensional explicit finite-difference stratified-storage model addressing through-flow, conduction, mixing, and time-step sensitivity.</span></p><p><strong><span>[7] Ghaddar, N. K., Al-Marafie, A. M., &amp; Al-Kandari, A. (1989).</span></strong><span> Numerical simulation of stratification behaviour in thermal storage tanks. </span><em><span>Applied Energy, 32</span></em><span>(3), 225-239.</span><br><span>DOI: </span><code><span>10.1016/0306-2619(89)90031-7</span></code></p><p><span>This work develops a one-dimensional semi-implicit finite-difference model with inflow/outflow treatment and an effective diffusion representation of mixing.</span></p><div><hr></div><h2><span>Time integration</span></h2><p><strong><span>[8] Crank, J., &amp; Nicolson, P. (1947).</span></strong><span> A practical method for numerical evaluation of solutions of partial differential equations of the heat-conduction type. </span><em><span>Proceedings of the Cambridge Philosophical Society, 43</span></em><span>(1), 50-67.</span><br><span>DOI: </span><code><span>10.1017/S0305004100023197</span></code></p><p><span>This is the methodological basis of the θ = 0.5 Crank-Nicolson time-integration scheme used by the FD and FV models.</span></p><div><hr></div><h2><span>Finite-volume methodology</span></h2><p><strong><span>[9] Patankar, S. V. (1980).</span></strong><span> </span><em><span>Numerical Heat Transfer and Fluid Flow.</span></em><span> Hemisphere Publishing Corporation.</span></p><p><span>This is a foundational reference for control-volume discretisation of convection-diffusion equations, upwind treatment, conservation, and tridiagonal numerical solution.</span></p><div><hr></div><h2><span>Effective axial mixing</span></h2><p><strong><span>[10] Zurigat, Y. H., Ghajar, A. J., &amp; Moretti, P. M. (1988).</span></strong><span> Stratified thermal storage tank inlet mixing characterization. </span><em><span>Applied Energy, 30</span></em><span>(2), 99-111.</span><br><span>DOI: </span><code><span>10.1016/0306-2619(88)90007-4</span></code></p><p><span>This paper is relevant to the interpretation of effective diffusivity as a reduced-order representation of inlet-induced mixing.</span></p><div><hr></div><h1><span>59. Final methodological summary</span></h1><p><span>The four solvers in </span><code><span>dh-stratified-tank</span></code><span> should be understood as complementary representations:</span></p><p><strong><span>Plug flow</span></strong><span> provides a semi-Lagrangian piston-transport approximation with minimal assumed axial mixing.</span></p><p><strong><span>Multi-node</span></strong><span> represents the tank as well-mixed vertical layers connected through directional exchange and is appropriate for computationally inexpensive system studies.</span></p><p><strong><span>Finite difference</span></strong><span> solves the 1D advection-diffusion-loss equation from a differential/stencil viewpoint using upwind advection, central diffusion, and generalized θ integration.</span></p><p><strong><span>Finite volume</span></strong><span> solves the same underlying equation from a control-volume and face-flux viewpoint, emphasizing local conservation and boundary-flux interpretation.</span></p><p><span>For robust research use, model choice should be supported by numerical sensitivity analysis and, wherever possible, calibration or validation against measurements from the storage system of interest.</span></p><!--EndFragment-->
</body>
</html>