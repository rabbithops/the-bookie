# v1.1.0 - Odds API Optimization

## 🚀 Performance Improvements

This release focuses on optimizing API calls to The Odds API, resulting in significant cost savings and improved performance.

### Key Changes

- **Added 10-minute caching to `getScores()` method** - Prevents redundant API calls when checking scores multiple times
- **Implemented batch score fetching by sport** - Groups pending bets by sport and pre-fetches scores in a single batch
- **Enhanced cache management** - Added `clearScoresCache()` method and improved cache statistics
- **Updated periodic cache clearing** - Clears both result and scores caches every 6 hours

### Impact

- **70% reduction in daily score API calls** (from ~192 to ~58 calls per day)
- Faster response times with cached data
- Better rate limit management
- Lower API costs

### Technical Details

See [ODDS_API_OPTIMIZATION.md](https://github.com/rabbithops/thebookie/blob/master/ODDS_API_OPTIMIZATION.md) for comprehensive documentation including:
- Detailed problem analysis
- Cache configuration
- Monitoring recommendations
- Future optimization opportunities

### Files Modified

- `src/services/oddsService.ts` - Added scores caching
- `src/services/resultService.ts` - Implemented batch fetching
- `src/jobs/checkResults.ts` - Updated cache clearing logic
- `ODDS_API_OPTIMIZATION.md` - New documentation file

### Upgrade Notes

No breaking changes. Simply pull the latest code and restart your bot. The optimizations will take effect immediately.

### Monitoring

Check console logs for "Using cached scores for {sport}" messages to verify the caching is working correctly.
