# Azure AD

> **Documento histórico: usar Microsoft Entra ID.**
> Azure Active Directory (Azure AD) cambió de nombre a **Microsoft Entra ID** en 2023. Es el mismo servicio con otro nombre, no un producto distinto. Los nombres de licencia Free, Basic, P1 y P2 que aparecen abajo corresponden a la etapa anterior.
>
> Para trabajo nuevo, usar y migrar a Microsoft Entra ID. Ver [Microsoft-Entra-ID.md](../../server/Identity_IAM/Microsoft-Entra-ID.md).
>
> En código, scripts y documentación, conviene reemplazar:
> - El nombre "Azure AD" por "Microsoft Entra ID".
> - El módulo de PowerShell `AzureAD` y `MSOnline`, que están obsoletos, por Microsoft Graph PowerShell.
> - La biblioteca ADAL y el endpoint v1 por MSAL y el endpoint v2 de la plataforma de identidad de Microsoft.
> - Azure AD Graph, que está retirado, por Microsoft Graph.
>
> Esta página se conserva solo como referencia de contenido antiguo.


# Licensing


Understanding Azure Active Directory Licensing (Free, Basic, P1, P2)
https://www.agileit.com/news/understanding-azure-active-directory-licensing-free-basic-p1-p2/

# Revisiones


Conditional Access
The modern security perimeter now extends beyond an organization's network to include user and device identity. Organizations can use identity-driven signals as part of their access control decisions.
https://docs.microsoft.com/en-us/azure/active-directory/conditional-access/overview