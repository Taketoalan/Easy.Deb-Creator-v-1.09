
# Easy .Deb Creator v1.09

El programa crea una estructura válida de paquete Debian (DEBIAN/control), 
copia los archivos o directorios seleccionados a la ruta de instalación 
que elijas dentro del sistema (por defecto /usr/local/bin/) y ejecuta 
dpkg-deb --build para generar el archivo .deb final.

## Requisitos previos

Antes de compilar, asegúrate de tener instaladas las herramientas de 
desarrollo de GTK3 y dpkg-deb (viene por defecto en Debian, Ubuntu, Linux Mint, etc.):

## Bash

sudo apt update
sudo apt install build-essential libgtk-3-dev dpkg-dev

## Codigo Fuente (easy_deb_creator.c)

#include <gtk/gtk.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>

typedef struct {
    GtkWidget *window;
    GtkWidget *entry_name;
    GtkWidget *entry_version;
    GtkWidget *combo_arch;
    GtkWidget *entry_maintainer;
    GtkWidget *entry_deps;
    GtkWidget *text_desc;
    GtkWidget *file_chooser_btn;
    GtkWidget *entry_install_path;
    GtkWidget *folder_chooser_btn;
    GtkWidget *check_desktop;
    GtkWidget *combo_category;
    GtkWidget *check_terminal;
    GtkWidget *icon_chooser_btn;
} AppWidgets;

void show_message(GtkWindow *parent, GtkMessageType type, const char *title, const char *message) {
    GtkWidget *dialog = gtk_message_dialog_new(parent,
                                               GTK_DIALOG_DESTROY_WITH_PARENT,
                                               type,
                                               GTK_BUTTONS_OK,
                                               "%s", title);
    gtk_message_dialog_format_secondary_text(GTK_MESSAGE_DIALOG(dialog), "%s", message);
    gtk_dialog_run(GTK_DIALOG(dialog));
    gtk_widget_destroy(dialog);
}

void on_check_desktop_toggled(GtkToggleButton *toggle_button, gpointer data) {
    AppWidgets *app = (AppWidgets *)data;
    gboolean active = gtk_toggle_button_get_active(toggle_button);
    gtk_widget_set_sensitive(app->combo_category, active);
    gtk_widget_set_sensitive(app->check_terminal, active);
    gtk_widget_set_sensitive(app->icon_chooser_btn, active);
}

void on_build_clicked(GtkWidget *widget, gpointer data) {
    AppWidgets *app = (AppWidgets *)data;

    const char *pkg_name = gtk_entry_get_text(GTK_ENTRY(app->entry_name));
    const char *pkg_version = gtk_entry_get_text(GTK_ENTRY(app->entry_version));
    gchar *pkg_arch = gtk_combo_box_text_get_active_text(GTK_COMBO_BOX_TEXT(app->combo_arch));
    const char *pkg_maintainer = gtk_entry_get_text(GTK_ENTRY(app->entry_maintainer));
    const char *pkg_deps = gtk_entry_get_text(GTK_ENTRY(app->entry_deps));
    const char *install_path = gtk_entry_get_text(GTK_ENTRY(app->entry_install_path));

    gchar *source_file = gtk_file_chooser_get_filename(GTK_FILE_CHOOSER(app->file_chooser_btn));
    gchar *output_dir = gtk_file_chooser_get_filename(GTK_FILE_CHOOSER(app->folder_chooser_btn));

    gboolean create_desktop = gtk_toggle_button_get_active(GTK_TOGGLE_BUTTON(app->check_desktop));
    gchar *desktop_cat = gtk_combo_box_text_get_active_text(GTK_COMBO_BOX_TEXT(app->combo_category));
    gboolean run_in_terminal = gtk_toggle_button_get_active(GTK_TOGGLE_BUTTON(app->check_terminal));
    gchar *icon_file = gtk_file_chooser_get_filename(GTK_FILE_CHOOSER(app->icon_chooser_btn));

    GtkTextBuffer *buffer = gtk_text_view_get_buffer(GTK_TEXT_VIEW(app->text_desc));
    GtkTextIter start, end;
    gtk_text_buffer_get_bounds(buffer, &start, &end);
    gchar *pkg_desc = gtk_text_buffer_get_text(buffer, &start, &end, FALSE);

    if (strlen(pkg_name) == 0 || strlen(pkg_version) == 0 || strlen(pkg_maintainer) == 0 ||
        source_file == NULL || output_dir == NULL || strlen(install_path) == 0) {
        show_message(GTK_WINDOW(app->window), GTK_MESSAGE_ERROR,
                     "Faltan datos obligatorios",
                     "Completa nombre, versión, mantenedor, ruta de destino y selecciona el archivo y carpeta de salida.");
        goto cleanup;
    }

    char temp_dir[512];
    snprintf(temp_dir, sizeof(temp_dir), "/tmp/easy_deb_%s_%d", pkg_name, getpid());

    const char *clean_install_path = (install_path[0] == '/') ? install_path + 1 : install_path;
    const char *base_filename = g_path_get_basename(source_file);

    char cmd[4096];
    snprintf(cmd, sizeof(cmd), "mkdir -p \"%s/DEBIAN\" \"%s/%s\"", temp_dir, temp_dir, clean_install_path);
    if (system(cmd) != 0) {
        show_message(GTK_WINDOW(app->window), GTK_MESSAGE_ERROR, "Error de sistema", "No se pudo crear el directorio temporal.");
        goto cleanup;
    }

    // Escribir DEBIAN/control
    char control_path[600];
    snprintf(control_path, sizeof(control_path), "%s/DEBIAN/control", temp_dir);
    FILE *fp = fopen(control_path, "w");
    if (!fp) {
        show_message(GTK_WINDOW(app->window), GTK_MESSAGE_ERROR, "Error de archivo", "No se pudo escribir DEBIAN/control.");
        goto cleanup;
    }

    fprintf(fp, "Package: %s\n", pkg_name);
    fprintf(fp, "Version: %s\n", pkg_version);
    fprintf(fp, "Section: utils\n");
    fprintf(fp, "Priority: optional\n");
    fprintf(fp, "Architecture: %s\n", pkg_arch);
    if (strlen(pkg_deps) > 0) {
        fprintf(fp, "Depends: %s\n", pkg_deps);
    }
    fprintf(fp, "Maintainer: %s\n", pkg_maintainer);
    fprintf(fp, "Description: %s\n", (strlen(pkg_desc) > 0) ? pkg_desc : "Paquete creado con Easy .Deb Creator");
    fclose(fp);

    // Copiar archivo o carpeta principal
    snprintf(cmd, sizeof(cmd), "cp -r \"%s\" \"%s/%s/\"", source_file, temp_dir, clean_install_path);
    if (system(cmd) != 0) {
        show_message(GTK_WINDOW(app->window), GTK_MESSAGE_ERROR, "Error al copiar", "No se pudo copiar el archivo seleccionado.");
        goto cleanup;
    }

    // Soporte de ícono y lanzador .desktop
    if (create_desktop) {
        char icon_name_target[256];
        snprintf(icon_name_target, sizeof(icon_name_target), "%s", pkg_name);

        if (icon_file != NULL) {
            snprintf(cmd, sizeof(cmd), "mkdir -p \"%s/usr/share/icons/hicolor/256x256/apps\"", temp_dir);
            system(cmd);

            snprintf(cmd, sizeof(cmd), "cp \"%s\" \"%s/usr/share/icons/hicolor/256x256/apps/%s.png\"",
                     icon_file, temp_dir, pkg_name);
            system(cmd);
        }

        snprintf(cmd, sizeof(cmd), "mkdir -p \"%s/usr/share/applications\"", temp_dir);
        system(cmd);

        char desktop_path[650];
        snprintf(desktop_path, sizeof(desktop_path), "%s/usr/share/applications/%s.desktop", temp_dir, pkg_name);
        FILE *dfp = fopen(desktop_path, "w");
        if (!dfp) {
            show_message(GTK_WINDOW(app->window), GTK_MESSAGE_ERROR, "Error de archivo", "No se pudo crear el archivo .desktop.");
            goto cleanup;
        }

        char exec_full_path[1024];
        snprintf(exec_full_path, sizeof(exec_full_path), "/%s/%s", clean_install_path, base_filename);

        fprintf(dfp, "[Desktop Entry]\n");
        fprintf(dfp, "Type=Application\n");
        fprintf(dfp, "Name=%s\n", pkg_name);
        fprintf(dfp, "Comment=%s\n", (strlen(pkg_desc) > 0) ? pkg_desc : pkg_name);
        fprintf(dfp, "Exec=%s\n", exec_full_path);
        fprintf(dfp, "Icon=%s\n", (icon_file != NULL) ? icon_name_target : "application-x-executable");
        fprintf(dfp, "Terminal=%s\n", run_in_terminal ? "true" : "false");
        fprintf(dfp, "Categories=%s;\n", desktop_cat ? desktop_cat : "Utility");
        fclose(dfp);
    }

    // Ajustar permisos estándar para evitar errores de dpkg-deb
    snprintf(cmd, sizeof(cmd), "find \"%s\" -type d -exec chmod 755 {} +", temp_dir);
    system(cmd);

    if (create_desktop) {
        snprintf(cmd, sizeof(cmd), "chmod 644 \"%s/usr/share/applications/%s.desktop\"", temp_dir, pkg_name);
        system(cmd);
        if (icon_file != NULL) {
            snprintf(cmd, sizeof(cmd), "chmod 644 \"%s/usr/share/icons/hicolor/256x256/apps/%s.png\"", temp_dir, pkg_name);
            system(cmd);
        }
    }

    char deb_output[1024];
    snprintf(deb_output, sizeof(deb_output), "%s/%s_%s_%s.deb", output_dir, pkg_name, pkg_version, pkg_arch);
    snprintf(cmd, sizeof(cmd), "dpkg-deb --build \"%s\" \"%s\"", temp_dir, deb_output);

    int build_status = system(cmd);

    snprintf(cmd, sizeof(cmd), "rm -rf \"%s\"", temp_dir);
    system(cmd);

    if (build_status == 0) {
        char success_msg[1200];
        snprintf(success_msg, sizeof(success_msg), "El paquete se creó correctamente en:\n%s", deb_output);
        show_message(GTK_WINDOW(app->window), GTK_MESSAGE_INFO, "¡Paquete .deb generado!", success_msg);
    } else {
        show_message(GTK_WINDOW(app->window), GTK_MESSAGE_ERROR, "Error en dpkg-deb",
                     "Falló la creación del paquete. Revisa el nombre del paquete (solo minúsculas, números y guiones).");
    }

cleanup:
    g_free(pkg_arch);
    g_free(source_file);
    g_free(output_dir);
    g_free(desktop_cat);
    g_free(icon_file);
    g_free(pkg_desc);
}

int main(int argc, char *argv[]) {
    gtk_init(&argc, &argv);

    AppWidgets *app = g_slice_new(AppWidgets);

    app->window = gtk_window_new(GTK_WINDOW_TOPLEVEL);
    gtk_window_set_title(GTK_WINDOW(app->window), "Easy .Deb Creator");
    gtk_window_set_default_size(GTK_WINDOW(app->window), 560, 650);
    gtk_window_set_position(GTK_WINDOW(app->window), GTK_WIN_POS_CENTER);
    gtk_container_set_border_width(GTK_CONTAINER(app->window), 15);
    g_signal_connect(app->window, "destroy", G_CALLBACK(gtk_main_quit), NULL);

    GtkWidget *grid = gtk_grid_new();
    gtk_grid_set_row_spacing(GTK_GRID(grid), 9);
    gtk_grid_set_column_spacing(GTK_GRID(grid), 12);
    gtk_container_add(GTK_CONTAINER(app->window), grid);

    int row = 0;

    GtkWidget *header = gtk_label_new(NULL);
    gtk_label_set_markup(GTK_LABEL(header), "<span size='x-large' weight='bold'>Easy .Deb Creator</span>");
    gtk_grid_attach(GTK_GRID(grid), header, 0, row++, 2, 1);

    // Nombre del paquete
    GtkWidget *lbl_name = gtk_label_new("Nombre del paquete (*):");
    gtk_widget_set_halign(lbl_name, GTK_ALIGN_END);
    app->entry_name = gtk_entry_new();
    gtk_entry_set_placeholder_text(GTK_ENTRY(app->entry_name), "ej. mi-programa");
    gtk_widget_set_hexpand(app->entry_name, TRUE);
    gtk_grid_attach(GTK_GRID(grid), lbl_name, 0, row, 1, 1);
    gtk_grid_attach(GTK_GRID(grid), app->entry_name, 1, row++, 1, 1);

    // Versión
    GtkWidget *lbl_version = gtk_label_new("Versión (*):");
    gtk_widget_set_halign(lbl_version, GTK_ALIGN_END);
    app->entry_version = gtk_entry_new();
    gtk_entry_set_text(GTK_ENTRY(app->entry_version), "1.0.0");
    gtk_grid_attach(GTK_GRID(grid), lbl_version, 0, row, 1, 1);
    gtk_grid_attach(GTK_GRID(grid), app->entry_version, 1, row++, 1, 1);

    // Arquitectura
    GtkWidget *lbl_arch = gtk_label_new("Arquitectura:");
    gtk_widget_set_halign(lbl_arch, GTK_ALIGN_END);
    app->combo_arch = gtk_combo_box_text_new();
    gtk_combo_box_text_append_text(GTK_COMBO_BOX_TEXT(app->combo_arch), "amd64");
    gtk_combo_box_text_append_text(GTK_COMBO_BOX_TEXT(app->combo_arch), "arm64");
    gtk_combo_box_text_append_text(GTK_COMBO_BOX_TEXT(app->combo_arch), "all");
    gtk_combo_box_text_append_text(GTK_COMBO_BOX_TEXT(app->combo_arch), "i386");
    gtk_combo_box_set_active(GTK_COMBO_BOX(app->combo_arch), 0);
    gtk_grid_attach(GTK_GRID(grid), lbl_arch, 0, row, 1, 1);
    gtk_grid_attach(GTK_GRID(grid), app->combo_arch, 1, row++, 1, 1);

    // Mantenedor
    GtkWidget *lbl_maint = gtk_label_new("Mantenedor (*):");
    gtk_widget_set_halign(lbl_maint, GTK_ALIGN_END);
    app->entry_maintainer = gtk_entry_new();
    gtk_entry_set_placeholder_text(GTK_ENTRY(app->entry_maintainer), "Tu Nombre <tu@email.com>");
    gtk_grid_attach(GTK_GRID(grid), lbl_maint, 0, row, 1, 1);
    gtk_grid_attach(GTK_GRID(grid), app->entry_maintainer, 1, row++, 1, 1);

    // Dependencias
    GtkWidget *lbl_deps = gtk_label_new("Dependencias:");
    gtk_widget_set_halign(lbl_deps, GTK_ALIGN_END);
    app->entry_deps = gtk_entry_new();
    gtk_entry_set_placeholder_text(GTK_ENTRY(app->entry_deps), "ej. libc6, libgtk-3-0");
    gtk_grid_attach(GTK_GRID(grid), lbl_deps, 0, row, 1, 1);
    gtk_grid_attach(GTK_GRID(grid), app->entry_deps, 1, row++, 1, 1);

    // Descripción
    GtkWidget *lbl_desc = gtk_label_new("Descripción:");
    gtk_widget_set_halign(lbl_desc, GTK_ALIGN_END);
    gtk_widget_set_valign(lbl_desc, GTK_ALIGN_START);
    GtkWidget *scroll_win = gtk_scrolled_window_new(NULL, NULL);
    gtk_widget_set_size_request(scroll_win, -1, 60);
    gtk_scrolled_window_set_shadow_type(GTK_SCROLLED_WINDOW(scroll_win), GTK_SHADOW_IN);
    app->text_desc = gtk_text_view_new();
    gtk_text_view_set_wrap_mode(GTK_TEXT_VIEW(app->text_desc), GTK_WRAP_WORD);
    gtk_container_add(GTK_CONTAINER(scroll_win), app->text_desc);
    gtk_grid_attach(GTK_GRID(grid), lbl_desc, 0, row, 1, 1);
    gtk_grid_attach(GTK_GRID(grid), scroll_win, 1, row++, 1, 1);

    // Archivo a incluir
    GtkWidget *lbl_file = gtk_label_new("Archivo a incluir (*):");
    gtk_widget_set_halign(lbl_file, GTK_ALIGN_END);
    app->file_chooser_btn = gtk_file_chooser_button_new("Seleccionar archivo", GTK_FILE_CHOOSER_ACTION_OPEN);
    gtk_grid_attach(GTK_GRID(grid), lbl_file, 0, row, 1, 1);
    gtk_grid_attach(GTK_GRID(grid), app->file_chooser_btn, 1, row++, 1, 1);

    // Ruta de destino
    GtkWidget *lbl_path = gtk_label_new("Ruta de destino (*):");
    gtk_widget_set_halign(lbl_path, GTK_ALIGN_END);
    app->entry_install_path = gtk_entry_new();
    gtk_entry_set_text(GTK_ENTRY(app->entry_install_path), "/usr/local/bin");
    gtk_grid_attach(GTK_GRID(grid), lbl_path, 0, row, 1, 1);
    gtk_grid_attach(GTK_GRID(grid), app->entry_install_path, 1, row++, 1, 1);

    // Checkbox lanzador .desktop
    app->check_desktop = gtk_check_button_new_with_label("Crear lanzador en menú de aplicaciones (.desktop)");
    gtk_toggle_button_set_active(GTK_TOGGLE_BUTTON(app->check_desktop), TRUE);
    g_signal_connect(app->check_desktop, "toggled", G_CALLBACK(on_check_desktop_toggled), app);
    gtk_grid_attach(GTK_GRID(grid), app->check_desktop, 0, row++, 2, 1);

    // Categoría del lanzador
    GtkWidget *lbl_cat = gtk_label_new("Categoría del menú:");
    gtk_widget_set_halign(lbl_cat, GTK_ALIGN_END);
    app->combo_category = gtk_combo_box_text_new();
    gtk_combo_box_text_append_text(GTK_COMBO_BOX_TEXT(app->combo_category), "Utility");
    gtk_combo_box_text_append_text(GTK_COMBO_BOX_TEXT(app->combo_category), "Development");
    gtk_combo_box_text_append_text(GTK_COMBO_BOX_TEXT(app->combo_category), "Game");
    gtk_combo_box_text_append_text(GTK_COMBO_BOX_TEXT(app->combo_category), "Network");
    gtk_combo_box_text_append_text(GTK_COMBO_BOX_TEXT(app->combo_category), "Graphics");
    gtk_combo_box_text_append_text(GTK_COMBO_BOX_TEXT(app->combo_category), "Office");
    gtk_combo_box_set_active(GTK_COMBO_BOX(app->combo_category), 0);
    gtk_grid_attach(GTK_GRID(grid), lbl_cat, 0, row, 1, 1);
    gtk_grid_attach(GTK_GRID(grid), app->combo_category, 1, row++, 1, 1);

    // Ícono de la aplicación
    GtkWidget *lbl_icon = gtk_label_new("Ícono de la app (.png):");
    gtk_widget_set_halign(lbl_icon, GTK_ALIGN_END);
    app->icon_chooser_btn = gtk_file_chooser_button_new("Seleccionar ícono PNG", GTK_FILE_CHOOSER_ACTION_OPEN);
    GtkFileFilter *filter = gtk_file_filter_new();
    gtk_file_filter_set_name(filter, "Imágenes PNG");
    gtk_file_filter_add_pattern(filter, "*.png");
    gtk_file_chooser_add_filter(GTK_FILE_CHOOSER(app->icon_chooser_btn), filter);
    gtk_grid_attach(GTK_GRID(grid), lbl_icon, 0, row, 1, 1);
    gtk_grid_attach(GTK_GRID(grid), app->icon_chooser_btn, 1, row++, 1, 1);

    // Ejecutar en terminal
    app->check_terminal = gtk_check_button_new_with_label("Ejecutar en terminal");
    gtk_toggle_button_set_active(GTK_TOGGLE_BUTTON(app->check_terminal), FALSE);
    gtk_grid_attach(GTK_GRID(grid), app->check_terminal, 1, row++, 1, 1);

    // Carpeta de salida
    GtkWidget *lbl_out = gtk_label_new("Guardar .deb en (*):");
    gtk_widget_set_halign(lbl_out, GTK_ALIGN_END);
    app->folder_chooser_btn = gtk_file_chooser_button_new("Seleccionar carpeta de salida", GTK_FILE_CHOOSER_ACTION_SELECT_FOLDER);
    gtk_grid_attach(GTK_GRID(grid), lbl_out, 0, row, 1, 1);
    gtk_grid_attach(GTK_GRID(grid), app->folder_chooser_btn, 1, row++, 1, 1);

    // Botón crear .deb
    GtkWidget *btn_build = gtk_button_new_with_label("Crear Paquete .deb");
    gtk_widget_set_margin_top(btn_build, 8);
    g_signal_connect(btn_build, "clicked", G_CALLBACK(on_build_clicked), app);
    gtk_grid_attach(GTK_GRID(grid), btn_build, 0, row++, 2, 1);

    gtk_widget_show_all(app->window);
    gtk_main();

    g_slice_free(AppWidgets, app);
    return 0;
}

## Compilacion y Ejecucion

Abre una terminal en el directorio donde guardaste el archivo y ejecuta:

## Bash

gcc easy_deb_creator.c -o easy_deb_creator `pkg-config --cflags --libs gtk+-3.0`

Luego inicia el programa con:

## Bash

./easy_deb_creator

## Notas de uso rápido

Nombre del paquete: Debian exige que el nombre del paquete esté en minúsculas, sin espacios y solo use letras, números o guiones (-).

Archivo a incluir y Ruta de destino: Si seleccionas un binario compilado (por ejemplo, mi_app) y dejas la ruta de destino en /usr/local/bin, al instalar el .deb generado el usuario podrá ejecutar mi_app desde cualquier terminal.

Instalación de prueba: Puedes probar el paquete resultante ejecutando sudo dpkg -i nombre_del_paquete.deb o abriéndolo con tu instalador gráfico de software.

## Nueva funcion añadida

Selector de ícono: Copia el ícono seleccionado (recomendado PNG de 256x256 px) a /usr/share/icons/hicolor/256x256/apps/<nombre_paquete>.png.

Opción "Crear lanzador (.desktop)": Genera automáticamente <nombre_paquete>.desktop en /usr/share/applications/ apuntando al ejecutable en <ruta_destino>/<nombre_archivo> y al ícono instalado.

Permisos correctos para .deb: Asigna 755 a directorios y 644 a archivos .desktop e íconos, evitando advertencias de dpkg-deb.

## Compilación y ejecución

## Bash

gcc easy_deb_creator.c -o easy_deb_creator `pkg-config --cflags --libs gtk+-3.0`
./easy_deb_creator

