# Bloomberg API Wrapper

## How to use it

<p>
Initialize request with as a object BloombergHistoricalDataRequest. Add request details and call  Engine.RetrieveData. Generic class should be class you want to fill with the data. The response will be of corresponding format. List or class filled. Overrides are possible. with an attribute.</p>
Requests available for use:
<br/>
<ul>
<li>BloombergDescriptionRequest</li>
<li>BloombergHistoricalDataRequest</li>
<li>BloombergIntradayDataRequest</li>
<li>BloombergIntradayTickDataRequest</li>
</ul>
<br/>
Every request has it's response
<br/><br/>
<pre><code>BloombergHistoricalDataRequest<Data> req = new BloombergHistoricalDataRequest<Data>();
            req.Periodicity = "DAILY";
            req.TimeFrom = From;
            req.TimeTo = To;
            req.AddSecurity(Symbol);
            var res = (BloombergHistoricalDataResponse<Data>)conn.Engine.RetrieveData<Data>(req);
            if (res[Symbol] != null)
                foreach (Data d in res[Symbol])
                {
                    result1.Add(d.Time.ToShortDateString());
                    result2.Add(d.Price);
                }

            resv[0] = result1.ToArray();
            resv[1] = result2.ToArray();
</code></pre>

## Generic class - data definition

<p>It's pretty simple. Mark properties with attributes specify field name if other than property name and specify if override.</p>
<pre><code>
  public class Data : BloombergDataClassAttribute
    {
         [BloombergDataAttribute(FieldName = "date")]
        public DateTime Time { get; set;}
        [BloombergDataAttribute(FieldName = "PX_LAST")]
        public double Price { get; set; }
    
    }

    public class BondInfo : BloombergDataClassAttribute {
        [BloombergDataAttribute(FieldName = "ISSUER")]
        public string Issuer { get; set; }
        [BloombergDataAttribute(FieldName = "GUARANTOR")]
        public string Guarantor { get; set; }
        [BloombergDataAttribute(FieldName = "COLLAT_TYP")]
        public string Collateral { get; set; }
        [BloombergDataAttribute(FieldName = "YRS_TO_MTY_ISSUE")]
        public double Maturity { get; set; }

        [BloombergDataAttribute(FieldName = "MATURITY")]
        public DateTime MaturityDate { get; set; }

        public string Bucket { get {
            if (Maturity <= 1) return "1Y";
            else if (Maturity <= 3) return "3Y";
            else if (Maturity <= 3) return "3Y";
            else if (Maturity <= 5) return "5Y";
            else if (Maturity <= 7) return "7Y";
            else if (Maturity <= 9) return "9Y";
            else if (Maturity <= 12) return "12Y";
            else if (Maturity <= 15) return "15Y";
            else if (Maturity <= 20) return "20Y";
            else if (Maturity <= 25) return "25Y";
            else if (Maturity <= 30) return "30Y";
            else return "50Y";
        } }
</code></pre>
<p>Short definition of attribute BloombergDataAttribute</p>
<pre><code>
     /// <summary>
    /// Bloomberg data attribute only assignable to property defines the data that should be serving as parameters, fields or overrides
    /// </summary>
    [AttributeUsage(AttributeTargets.Property | AttributeTargets.Field)]
    public class BloombergDataAttribute : Attribute
    {
        /// <summary>
        /// The fillable option specifies if this should be filled to the request
        /// </summary>
        public bool Fillable = true;
        /// <summary>
        /// The retrievable option specifies if this should be retrieved from the response, in some cases respond supplies unfilled fields in request so it's not dependet on fillable option
        /// </summary>
        public bool Retrievable = true;
        /// <summary>
        /// The name of bloomberg field
        /// </summary>
        public string FieldName = null;
        /// <summary>
        /// The name if field that is retrurned in response (in some cases is not equal to request so FieldName != ReturnName)
        /// </summary>
        public string ReturnName = null;

        /// <summary>
        /// The type of field which is in use
        /// </summary>
        public BloombergDataAttributeType Type = BloombergDataAttributeType.Field;

        /// <summary>
        /// Specifies if type is an array.
        /// </summary>
        public bool IsArray = false;

        /// <summary>
        /// The array underlying type
        /// </summary>
        public Type ArrayUnderlyingType;

        /// <summary>
        /// The array field names, should only be used if array is not a class.
        /// </summary>
        public string ArrayFieldName;


    }

    /// <summary>
    /// General definitions for cracking of the message on class level
    /// </summary>
    [AttributeUsage(AttributeTargets.Class)]
    public class BloombergDataClassAttribute : Attribute
    {
    }

    /// <summary>
    /// Specifies type of fields, which could be field or override
    /// </summary>
    public enum BloombergDataAttributeType
    {
        [Description("fields")]
        Field,
        [Description("override")]
        Override,
        [Description("parameter")]
        Parameter
    }


</code></pre>
