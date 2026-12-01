begin
  require 'github_changelog_generator/task'
rescue LoadError
  # github_changelog_generator is an optional group
else
  GitHubChangelogGenerator::RakeTask.new :changelog do |config|
    version = File.foreach('pyproject.toml')
      .find { |line| line.start_with?('version = ') }
      .split('=')
      .last
      .strip
      .delete('"')
    config.future_release = version
    config.header = "# Changelog\n\nAll notable changes to this project will be documented in this file."
    config.exclude_labels = %w[duplicate question invalid wontfix wont-fix skip-changelog github_actions]
    config.user = 'voxpupuli'
    config.project = 'pypuppetdb'
  end
end
