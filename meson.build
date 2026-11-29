project('snapshot-explorer', ['c', 'vala'],
  version: '0.2.0',
  meson_version: '>= 0.58.0',
  default_options: [
    'warning_level=2',
  ],
)

application_id = 'org.github.atheriel.snapshot-explorer'
application_path = '/' + application_id.replace('.', '/') + '/'
project_website = 'https://github.com/atheriel/snapshot-explorer'
issue_url = project_website + '/issues'

vapi_dir = meson.current_source_dir() / 'vapi'
add_project_arguments(['--vapidir', vapi_dir, '--enable-experimental-non-null'],
                      language: 'vala')

if get_option('flatpak')
  add_project_arguments('-D', 'FLATPAK', language: 'vala')
endif

i18n = import('i18n')
add_project_arguments(
  '-DGETTEXT_PACKAGE="@0@"'.format(meson.project_name()), language: 'c'
)

# Quoted configuration data, for C header files.
conf = configuration_data()
conf.set_quoted('APP_ID', application_id)
conf.set_quoted('VERSION', meson.project_version())
conf.set_quoted('PROJECT_WEBSITE', project_website)
conf.set_quoted('ISSUE_URL', issue_url)
conf.set_quoted('GETTEXT_PACKAGE', meson.project_name())
conf.set_quoted('LOCALEDIR', get_option('prefix') / get_option('localedir'))
config_h = configure_file(output: 'config.h', configuration: conf)
config_dep = declare_dependency(
  sources: config_h, include_directories: include_directories('.')
)

# Unquoted configuration data.
data_conf = configuration_data()
data_conf.set('APP_ID', application_id)
data_conf.set('APP_PATH', application_path)
data_conf.set('GETTEXT_PACKAGE', meson.project_name())
data_conf.set('VERSION', meson.project_version())
data_conf.set('PROJECT_WEBSITE', project_website)
data_conf.set('ISSUE_URL', issue_url)

subdir('data')
subdir('src')
subdir('po')

nautilus_feature = get_option('nautilus-extension')
if get_option('flatpak') and nautilus_feature.enabled()
  error('The Nautilus extension cannot run under Flatpak.')
endif
if not get_option('flatpak') and not nautilus_feature.disabled()
  subdir('nautilus')
endif

meson.add_install_script('build-aux/meson/postinstall.py')
