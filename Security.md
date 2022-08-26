tnz uses Python 3.10 and SSL which are pretty aggressive in causing failures for algorithms/options that are not secure enough.  If you receive an SSl message, there is a good chance of a security weakness in the host.

The best course of action is to request that the server be updated to support security best practices in terms of supported encryption algorithms and key sizes. 

The other option is to try to use the "less secure" way that the server is "forcing". If this is a problem with the changes in Python 3.10, doing export ZTI_SECLEVEL=1 before starting zti should accept the "less secure" option by downgrading the level from 2 to 1.