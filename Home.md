Welcome to the django wiki!

one-2-one
one-2-many

class ArticleAdmin(admin.ModelAdmin):
    list_select_related = ('author', 'category')


many-2-many

from django.contrib import admin

class TestModelAdmin(admin.ModelAdmin):
    def get_queryset(self, request):
        test_model_qs = super(TestModelAdmin, self).get_queryset(request)
        test_model_qs = test_model_qs.prefetch_related('many-to-many-field')
        return test_model_qs

https://docs.djangoproject.com/en/4.1/ref/contrib/admin/#django.contrib.admin.ModelAdmin.raw_id_fields
https://levelup.gitconnected.com/speed-up-your-django-admin-by-removing-sql-counts-optimizing-django-part-2-f5e09da667c


from django.core.paginator import Paginator
class NoCountPaginator(Paginator):
    @property
    def count(self):
        return 999999999 # Some arbitrarily large number,
                         # so we can still get our page tab.

from django.contrib import admin
from . import modelsclass UserAdmin(admin.ModelAdmin):
    model = models.User
    paginator = NoCountPaginator
    show_full_result_count = Falseadmin.site.register(models.User, UserAdmin)

