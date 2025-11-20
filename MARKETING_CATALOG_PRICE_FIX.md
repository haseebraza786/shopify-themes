# Marketing Catalog Price Fix - Bahrain Market

## Problem Summary
Prices in Bahrain were showing incorrectly because:
1. Shopify Marketing Catalog was set up with specific prices for Bahrain market
2. Currency conversion app (Booster Currency) and custom scripts were overriding these prices
3. Exchange rate conversions were being applied even when Marketing Catalog prices were already correct

## Solution Implemented

### 1. Protected Marketing Catalog Prices
- Added `data-marketing-catalog-price="true"` attribute to all price elements in `snippets/price.liquid`
- Added `data-currency="{{ cart.currency.iso_code }}"` to track the currency of each price
- This marks prices that come from Shopify's Marketing Catalog system

### 2. Modified Currency Conversion Scripts
- Updated `templates/cart.checkout.liquid` and `templates/page.checkout.liquid`
- Currency conversion functions now skip prices with `data-marketing-catalog-price="true"`
- Only converts prices that are NOT from Marketing Catalog
- Uses Shopify's native currency (`{{ cart.currency.iso_code }}`) instead of localStorage

### 3. Added Protection Script
- Added a protection script in `layout/theme.liquid`
- Monitors for changes to Marketing Catalog prices
- Restores original prices if they're modified by currency conversion apps
- Uses MutationObserver to detect and fix unauthorized changes

### 4. Booster Currency App
- Currently disabled (`"enabled":false` in `snippets/booster-currency.liquid`)
- If you need to enable it, ensure it's configured to respect Marketing Catalog prices
- The protection script will prevent it from overriding Marketing Catalog prices

## Files Modified

1. **snippets/price.liquid**
   - Added `data-marketing-catalog-price="true"` to all price elements
   - Added `data-currency` attribute to track currency

2. **templates/cart.checkout.liquid**
   - Modified `replaceCurrencyOnCheckout()` to skip Marketing Catalog prices
   - Only runs on checkout/cart pages, not product pages

3. **templates/page.checkout.liquid**
   - Same modifications as cart.checkout.liquid

4. **layout/theme.liquid**
   - Added protection script to prevent price overrides
   - Monitors DOM changes and restores Marketing Catalog prices if modified

## Testing Instructions

### For Bahrain Market:
1. **Clear browser cache** and test in incognito mode
2. **Visit a product page** in Bahrain market
3. **Check the price** - it should match the price set in Shopify Marketing Catalog
4. **Check browser console** - look for any errors related to currency conversion
5. **Verify the price** matches what's set in Shopify Admin → Marketing → Catalogs → [Your Catalog] → Prices

### To Verify Marketing Catalog Prices:
1. Go to Shopify Admin
2. Navigate to Marketing → Catalogs
3. Select your catalog
4. Check the prices set for Bahrain market
5. Compare with what's displayed on the website

### Debugging:
- Open browser developer tools (F12)
- Check the Console tab for any errors
- Inspect price elements - they should have `data-marketing-catalog-price="true"`
- Check the `data-currency` attribute matches the current market currency
- Look for any scripts that might be modifying prices after page load

## Important Notes

1. **Marketing Catalog Must Be Configured**: Ensure your Marketing Catalog in Shopify has prices set for Bahrain market
2. **Market Detection**: Shopify automatically detects the market based on customer location or manual selection
3. **Currency Display**: Prices will display in the currency set for the market (e.g., BHD for Bahrain)
4. **Exchange Rates**: Exchange rate conversions are now only used for non-Marketing Catalog prices

## If Issues Persist

1. **Check Marketing Catalog Configuration**:
   - Verify prices are set correctly in Shopify Admin
   - Ensure Bahrain market is properly configured
   - Check that products are added to the catalog

2. **Check Booster Currency App**:
   - If enabled, ensure it's configured to respect Marketing Catalog prices
   - Consider disabling it if Marketing Catalog handles all pricing

3. **Check Browser Console**:
   - Look for JavaScript errors
   - Check if protection script is running
   - Verify prices have the correct data attributes

4. **Clear Cache**:
   - Clear browser cache
   - Clear Shopify theme cache (if using a caching app)
   - Test in incognito/private mode

## Next Steps

1. Test the changes in Bahrain market
2. Verify prices match Marketing Catalog settings
3. Test other markets to ensure they're not affected
4. Monitor for any issues in production
5. Consider disabling Booster Currency app if Marketing Catalog handles all pricing needs

## Support

If prices are still incorrect after these changes:
1. Check Shopify Marketing Catalog configuration
2. Verify market settings in Shopify Admin
3. Check browser console for errors
4. Test with different browsers/devices
5. Contact Shopify support if Marketing Catalog prices are not being served correctly

