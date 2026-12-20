---
title: Metered.SetMeteredKey
second_title: Aspose.BarCode for .NET API Reference
description: Metered method. Sets metered public and private key. If you purchase metered license when start application this API should be called normally this is enough. However if always fail to upload consumption data and exceed 24 hours the license will be set to evaluation status to avoid such case you should regularly check the license status if it is evaluation status call this API again
type: docs
weight: 40
url: /net/aspose.barcode/metered/setmeteredkey/
---
## SetMeteredKey(string, string) {#setmeteredkey}

Sets metered public and private key. If you purchase metered license, when start application, this API should be called, normally, this is enough. However, if always fail to upload consumption data and exceed 24 hours, the license will be set to evaluation status, to avoid such case, you should regularly check the license status, if it is evaluation status, call this API again.

```csharp
public void SetMeteredKey(string publicKey, string privateKey)
```

| Parameter | Type | Description |
| --- | --- | --- |
| publicKey | String | public key |
| privateKey | String | private key |

### See Also

* class [Metered](../)
* namespace [Aspose.BarCode](../../../aspose.barcode/)
* assembly [Aspose.BarCode](../../../)

---

## SetMeteredKey(string, string, string) {#setmeteredkey_1}

Tries online first, using the supplied token only during a service outage.

```csharp
public void SetMeteredKey(string publicKey, string privateKey, string accessToken)
```

| Parameter | Type | Description |
| --- | --- | --- |
| publicKey | String | public key |
| privateKey | String | private key |
| accessToken | String | access token |

### See Also

* class [Metered](../)
* namespace [Aspose.BarCode](../../../aspose.barcode/)
* assembly [Aspose.BarCode](../../../)


