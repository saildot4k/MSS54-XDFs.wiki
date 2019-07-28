# Aux Fan Speeds:
1. K_ELU_TKA (degC, Fan Speed)
2. K_ELU_V (Vehicle Speed, Fan Speed Ratio * K_ELU_TKA) 
3. K_ELU_KKOS_ERSATZ (Fan speed when there is no IHKA communication)
4. K_ELU_KKOS_Xof16 (Fan Speed based on AC Load)


> Change K_ELU_TKA values to requested fan speed. From there that value is multiplied by the K_ELU_V value, which will be your Aux fan speed.
> When removing AC, zero the values in K_ELU_KKOS_ERSATZ and E_ELU_KKOS_Xof16), so that fan does not run at the 60% default.

![](https://raw.githubusercontent.com/saildot4k/MSS54-XDFs/master/Engine%20Swap%20XDFs/PWM%20FAN%20WIRING/Fan%20Values%20w%20AC%20Z3M.png)

