source "https://rubygems.org"

ruby ">= 4.0.0"

# `jekyll` depends on `liquid ~> 4.0` which requires `bigdecimal` without
# declaring it as a dependency, so we add it here as a workaround.
# Remove `bigdecimal` only after a released `liquid` or `jekyll` version that
# provides it is locked in Gemfile.lock:
# https://github.com/jekyll/jekyll/issues/9774
# https://github.com/Shopify/liquid/pull/2163
gem "bigdecimal"
gem "jekyll"

group :jekyll_plugins do
  gem "jekyll-feed"
  gem "jekyll-paginate"
  gem "jekyll-redirect-from"
  gem "jekyll-seo-tag"
  gem "jekyll-sitemap"
end

group :development do
  gem "webrick"
end

group :test do
  gem "html-proofer"
  gem "rake"
end
