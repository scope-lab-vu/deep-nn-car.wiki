# Different Acceleration protocols tested on DeepNNCar

\section{Acceleration Protocols}
Four acceleration protocols are currently supported by DeepNNcar and executed by the client. This adds a level of security to ensure constant connectivity between the RPi and the client. These protocols can be selected by setting the appropriate boolean flag \emph{True} in Controller.py. All protocols are subject to the following constraint.
\begin{equation}
  ACC\in[ACC_0-R,ACC_0+F]
\end{equation}

\begin{equation}
    |error| < threshold
\end{equation}

Bounds for IR frequency
\begin{equation}
   \lambda\in[\dfrac{1}{T_{zd}},\dfrac{1}{T_{bt}}]
\end{equation}

\begin{equation}
   speed = \lambda\times\pi\times\\d
\end{equation}

\begin{equation}
  r\in[0,r_{max}]
\end{equation}

Where $ACC_0$ is the duty cycle when DeepNNCar is idle and $R$ and $F$ are respectively the user-specified reverse and forward range for the acceleration duty cycle.

\subsection{Default acceleration protocol}
By default, the user can control the speed indirectly by manipulating the duty cycle of the PWM signal. To adjust the speed, the user presses the right or left trigger on the xbox controller. 

\begin{equation}
  ACC = ACC_0 + RT*F + LT*R
\end{equation}

Where $RT$ is the right trigger signal $\in[0,1]$ and $LT$ is the left trigger signal $\in[0,1]$.

\subsection{Constant duty cycle acceleration protocol}
This protocol is simple to implement and useful when collecting data on a track with a consistent surface when a constant speed, not necessarily a specific speed in m/s, is required. Such a mode can be used to determine the relationship between duty cycle and true speed in m/s (fig. 4).

\begin{equation}
  ACC = ACC_0 + F
\end{equation}

\subsection{Steering-based constant duty cycle acceleration protocol}
This protocol is based off the realization that when turning, it is natural to slow down a vehicle. This mode is useful when collecting data on a uniform track with tight turns. This mode will capture more data on the turns than the constant duty cycle acceleration protocol alone. 

\begin{equation}
  ACC = ACC_0 + F - C*|S-S_0|
\end{equation}

Where $C$ is a constant, $S$ is the current steering value $\in[10,20]$, and $S_0$ is the idle duty cycle for acceleration.

\subsection{Cruise control acceleration protocol}
The proportional-integral-derivative (PID) controller is often used in control systems to regulate a continuously modulated control using a feedback loop. We use a PID controller to regulate the speed of DeepNNCar and to emulate the cruise control functionality present on many cars. To modify the speed of the car, we calculate an error value $e(t)$ as:

\begin{equation}
  e(t) = r(t) - y(t)
\end{equation}
where $r(t)$ and $y(t)$ are the set speed and measured speed respectively at time $t$ in m/s. We measure the current speed of DeepNNCar as described previously by using the IR coupler to calculate RPM.

Using this error signal, we calculate a control signal $u(t)$
\begin{equation}
  u(t) = K_pe(t) + K_i\int_{0}^{t} e(\tau) d\tau + K_d\frac{de(t)}{dt} 
\end{equation}
Where $K_p$ (proportional gain), $K_i$ (integral gain), and $K_d$ (derivative gain) are non-negative hyper parameters used to control the shape and response of the feedback loop. Using a trial-and-error method, the control coefficients were selected to be 0.013, 0.0001, 0.0002 respectively.

Once calculated, the control signal $u(t)$ can then be used to update the acceleration duty cycle with the following equation
\begin{equation}
  ACC(t+1) = ACC(t) + u(t)
\end{equation}

Cruise control has several useful applications. For our purposes, it was used in data collection and to test the limits of the autonomous driving accuracy in a controller manner. 

Using "UP" and "DOWN" on the directional pad, the user can change the reference speed. This protocol is restricted to only working in the forward direction.
